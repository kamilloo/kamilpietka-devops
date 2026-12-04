# AI Candidate Agent infrastructure

INF-01 prepares a standalone Compose project and a staged Caddy route for
`ai-candidate-agent.kamilpietka.dev`. Activation belongs to M6 after owner approval
and application release gates. Portfolio, Vouchers and Moja Biblioteka continue
to use the existing stack. The candidate project has its own Compose identity,
so the main project's orphan cleanup does not manage it. Both projects share
Caddy's proxy network. The candidate project has no published ports or Vouchers
backend access. Peers on the proxy network can reach the agent, so application
authentication is required for every protected API request.

## VPS baseline and release prerequisites

The owner reported Ubuntu 22.04 LTS, host Python 3.10.12, one vCPU, 971 MiB RAM
(about 476 MiB available), 511 MiB swap (about 244 MiB used), about 11 GB free
disk, Docker 29.8.2 and Compose v5.6.0. Caddy is containerized as
`kamilpietka-devops-caddy-1` and publishes 80 and 443. Host Python does not
determine the application image runtime.

Recheck live network and mount names, Caddy version and active config, storage
permissions and ownership mapping, public addressing and certificate issuance,
and memory, swap and CPU pressure at M6. The 256 MiB and 0.5 vCPU limits are
starting values pending measurement with the approved release and normal
existing-service load.

## Application image contract

[AI-Candidate-Agent](https://github.com/kamilloo/AI-Candidate-Agent) owns the
Dockerfile, published Linux image for the VPS architecture (Python 3.12 slim is
proposed), verified non-root numeric UID/GID, and the default process that runs
one Uvicorn worker on `0.0.0.0:8000`. Compose sets `WEB_CONCURRENCY=1`. The
image's startup command must honor it or explicitly use one worker. The image
must allow running `python -m candidate_agent.ops` offline and have usable mount
targets under `/app`.

The application owns the `ACA_` settings and production gates, including the
approved profile, provider and billable bounds, authentication and ledger
integrity. Confirm the settings and CLI against the selected release. The image
must use `ACA_PROFILE_PATH=/app/private/candidate.yaml` and
`ACA_DATABASE_PATH=/app/data/agent.db`, with write access to the SQLite parent
directory for journals and sidecars. Startup must fail closed on missing or
invalid required state. Database initialization is an explicit offline operation.
In M3 the application supplies `GET /v1/health`, which must be safe without
credentials and return only minimal status. It must not invoke Gemini, consume
allowance or expose configuration or database contents. Application logs should
contain operational metadata only. Authenticated API responses must use
`Cache-Control: no-store`.

This repository owns Compose, host storage and permissions, routing, DNS/TLS
procedures and operational checks. The release image reference, runtime IDs,
private inputs, and approval to run it remain owner-supplied.

## Owner runbook for M6

Run from the DevOps checkout on the VPS in Bash after authorization. Stop at
any failed prerequisite or check.

1. Establish current service health and identify Caddy's actual network and
   mounts. Match the live network to the main project's logical `web` network
   using network labels and membership. Verify the selected network is external
   to the candidate project, is not internal, and has no conflicting candidate
   alias. Set `verified_proxy_network` to the inspected runtime network name
   before the final command. Verify Caddy's admin listener is local to the
   container and its port is unpublished.

   ```bash
   ./scripts/health-check.sh
   caddy_container=kamilpietka-devops-caddy-1
   docker inspect --format '{{json .NetworkSettings.Networks}}' "$caddy_container"
   docker inspect --format '{{json .Mounts}}' "$caddy_container"
   docker port "$caddy_container"
   docker exec "$caddy_container" caddy version
   docker network inspect "$verified_proxy_network"
   ```

   Review `free -m`, `swapon --show`, `vmstat 1 5`,
   `df -h /opt`, `docker stats --no-stream`, and recent kernel OOM events.
   Proceed only with adequate headroom for the existing services.

2. Obtain the approved `ACA_IMAGE` (prefer a registry digest, otherwise an
   explicitly approved version tag). Set `approved_image` to that reference,
   pull it with `docker image pull "$approved_image"` and verify the image
   architecture and release metadata. Set `aca_uid` and `aca_gid` to the positive
   numeric IDs confirmed for that image. Check Docker user-namespace mapping
   before setting `host_aca_uid` and `host_aca_gid` to the corresponding host
   IDs. Do not use root for either the container UID or its primary GID.

3. Provision the private layout. Use a parent directory accessible to the
   authorized Docker operator and the Docker daemon. The example uses
   `operator_group`, a restricted group containing that operator. Reserve
   `install` for first-time provisioning. Inspect existing paths and ownership
   before proceeding to avoid overwriting existing state.

   ```bash
   sudo install -d -o root -g "$operator_group" -m 0750 /opt/ai-candidate-agent
   sudo install -d -o root -g "$operator_group" -m 0750 /opt/ai-candidate-agent/private
   sudo install -d -o "$host_aca_uid" -g "$host_aca_gid" -m 0700 /opt/ai-candidate-agent/data
   ```

   Place `compose.env` under `private/` using the checked-in
   `.env.example` as a template. Set the verified image, network, UID and GID.
   Supply the approved YAML as `private/candidate.yaml`, mode `0400`, owned by
   the mapped application UID/GID. Supply `private/.env` and `private/compose.env`
   as operator-owned mode `0600` files through a protected editor or transfer.
   The service `.env` uses literal, unquoted `KEY=value` entries. Supply
   release-approved `ACA_` settings there, including its environment,
   provider, paid-call switch, model, key and verified cost bounds as applicable.
   Compose sets the two container paths. Keep secrets out of the checkout,
   shell arguments and command output. Restrict Docker access because Docker
   administrators can inspect the container environment.

4. Scope all operations to the candidate project. Before running these
   commands, clear any exported `ACA_IMAGE`, `ACA_PROXY_NETWORK`, `ACA_UID` and
   `ACA_GID` values so the selected Compose env file controls them. Verify
   the expected paths are real directories and regular, nonempty files with the
   intended permissions. A missing runtime env file fails Compose resolution.
   The YAML bind has host path creation disabled.

   ```bash
   unset ACA_IMAGE ACA_PROXY_NETWORK ACA_UID ACA_GID
   aca() {
     docker compose --env-file /opt/ai-candidate-agent/private/compose.env \
       -f ai-candidate-agent/compose.yml -p ai-candidate-agent "$@"
   }

   sudo test -d /opt/ai-candidate-agent/data &&
     sudo test -f /opt/ai-candidate-agent/private/candidate.yaml &&
     sudo test -s /opt/ai-candidate-agent/private/candidate.yaml &&
     test -f /opt/ai-candidate-agent/private/.env &&
     test -s /opt/ai-candidate-agent/private/.env &&
     aca config --quiet
   ```

5. Initialize only a fresh ledger. Confirm the directory contains no previous
   database or sidecars and the selected image supports the M1 offline CLI.
   Use the application-supported offline settings for this invocation since
   production settings can require a database to exist already. If a database
   exists, follow the release's compatibility and integrity procedures and skip
   initialization.

   ```bash
   aca run --rm --no-deps -T --entrypoint python \
     -e ACA_ENVIRONMENT=development -e ACA_PROVIDER=fake -e ACA_PAID_CALLS_ENABLED=false \
     agent -m candidate_agent.ops init-db
   ```

   Verify `data/agent.db` exists with restricted ownership and permissions.
   Start only once the release gates and approved runtime settings permit it.

   ```bash
   aca up -d --no-build --pull never agent
   aca ps
   set -o pipefail
   docker exec "$caddy_container" wget -S -T 10 -O /dev/null \
     http://ai-candidate-agent:8000/v1/health 2>&1 |
     awk '$1 ~ /^HTTP\// { print $2; count++; status = $2 }
          END { exit !(count == 1 && status == 200) }'
   ```

   This opt-in check uses the Caddy container's network. Confirm the live
   image has `wget`, or use an approved disposable HTTP client on the same
   verified network. Require HTTP 200 without redirects or authorization.

6. Prepare the DNS/TLS and abuse settings manually in the Cloudflare dashboard.
   Add an A record only if the verified public origin address is IPv4. Use the
   verified VPS address and the certificate issuance method approved at M6.
   A DNS-only record can bootstrap a publicly trusted Caddy certificate when
   direct validation is permitted. Treat adding that record and loading the route
   as public activation. Verify the origin certificate covers the hostname and
   validates with the applicable trust chain before enabling the Cloudflare proxy
   with Full (strict). Scope changes to the candidate hostname where supported.
   Review the impact before changing any zone-wide setting. Set a cache rule
   to bypass cache for this hostname and verify rule precedence. Apply
   hostname-scoped abuse protection alongside application authentication,
   rate limits and accounting. [Full (strict)](https://developers.cloudflare.com/ssl/origin-configuration/ssl-modes/full-strict/)
   [Cache rules](https://developers.cloudflare.com/cache/how-to/cache-rules/settings/)

7. Stage and compare the complete proposed Caddyfile. Set `live_caddyfile` to
   the verified host source of the read-only `/etc/caddy/Caddyfile` bind mount.
   Reconcile any live configuration drift before proceeding and coordinate a
   window with no concurrent Caddy changes. Verify the existing config and
   route blocks are retained. The candidate upstream gets 75 seconds to return
   response headers, leaving room for the app's 60-second processing deadline.
   Confirm any live global timeout and Cloudflare's effective origin read timeout
   permit that window. Clients should allow at least 75 seconds plus connection
   and upload time (for example 90 seconds total). Keep Caddy admin access local.
   Do not enable sensitive header or request/response body logging.
   [Caddy transport settings](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy)
   [Cloudflare connection limits](https://developers.cloudflare.com/fundamentals/reference/connection-limits/)

   ```bash
   umask 077
   caddy_work=$(mktemp -d)
   sudo cat "$live_caddyfile" > "$caddy_work/previous"
   docker exec "$caddy_container" cat /etc/caddy/Caddyfile | cmp - "$caddy_work/previous"
   {
     cat "$caddy_work/previous"
     printf '\n'
     cat ai-candidate-agent/Caddyfile.example
   } > "$caddy_work/proposed"
   diff -u "$caddy_work/previous" "$caddy_work/proposed"
   caddy_stage="/tmp/${caddy_work##*/}.Caddyfile"
   docker exec -i "$caddy_container" sh -c 'umask 077; cat > "$1"' sh "$caddy_stage" \
     < "$caddy_work/proposed"
   docker exec "$caddy_container" caddy validate --config "$caddy_stage" --adapter caddyfile
   ```

   Review the diff (expected exit status 1 for the added block). If the live
   file uses relative imports, stage and validate the complete configuration
   with its imports resolved in the same container paths before proceeding.
   After validation and in the approved DNS/TLS activation window, write through
   the existing host file to preserve the bind-mounted inode. Check the mounted
   bytes and validate that file before graceful reload.

   ```bash
   sudo tee "$live_caddyfile" < "$caddy_work/proposed" >/dev/null &&
     docker exec "$caddy_container" cat /etc/caddy/Caddyfile | cmp - "$caddy_work/proposed" &&
     docker exec "$caddy_container" caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile &&
     docker exec "$caddy_container" caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
   ```

8. Verify the origin certificate and health with `curl --resolve`, setting
   `origin_ip` to the verified address. Check public DNS with `dig` and require
   HTTP 200 from both HTTPS checks. After Cloudflare proxy activation confirm
   the public certificate and edge cache bypass. Re-run existing service checks
   and confirm the `www.kamilpietka.dev` redirect.

   ```bash
   host=ai-candidate-agent.kamilpietka.dev
   curl -fsS --max-time 15 --resolve "$host:443:$origin_ip" \
     -o /dev/null -w '%{http_code}\n' "https://$host/v1/health"
   dig +short "$host" A
   curl -fsS --max-time 15 -o /dev/null -w '%{http_code}\n' "https://$host/v1/health"
   ./scripts/health-check.sh
   curl -fsSI --max-time 15 https://www.kamilpietka.dev/
   ```

9. Check actual agent and existing-service memory, swap, CPU and OOM behavior
   at idle and under approved representative load. Verify there are no host
   bindings for the application, and probe TCP/8000 on the origin from an
   authorized external machine to confirm it is unreachable.

   ```bash
   agent_id=$(aca ps -q agent)
   docker stats --no-stream
   docker inspect --format 'OOM={{.State.OOMKilled}} Restarts={{.RestartCount}} Ports={{json .HostConfig.PortBindings}}' "$agent_id"
   docker port "$agent_id"
   free -m
   vmstat 1 5
   ```

## Service operations and rollback

Use `aca stop agent`, `aca restart agent` and `aca logs --tail=100 agent`.
Restart keeps the current container configuration. For an update, keep the
previous approved digest and protected configuration, confirm rollback
compatibility with the persistent database, then explicitly pull the approved
replacement and rerun `aca config --quiet` and
`aca up -d --no-build --pull never agent`. Run the same health and resource checks.

If routing activation fails, restore the previous complete file through the
same verified bind mount. Keep the protected backup through the rollback window.
If other routes changed after activation, coordinate with the owner and remove
only the candidate block from the current complete file, then validate and reload.
Restore only the candidate DNS and edge settings to their prior state.

```bash
sudo tee "$live_caddyfile" < "$caddy_work/previous" >/dev/null &&
  docker exec "$caddy_container" cat /etc/caddy/Caddyfile | cmp - "$caddy_work/previous" &&
  docker exec "$caddy_container" caddy validate --config /etc/caddy/Caddyfile --adapter caddyfile &&
  docker exec "$caddy_container" caddy reload --config /etc/caddy/Caddyfile --adapter caddyfile
./scripts/health-check.sh
```

If rolling back the image, stop only `agent` and select the previously approved
digest and compatible settings. Recreate only that service as above. If the
current schema cannot run with the previous image, leave the service stopped
for application-owner recovery. Keep the current SQLite database, budget ledger,
credentials and audit records. Restoring a stale snapshot can undo budget
reservations or revocations. Do not rerun initialization or replace the data
directory. After the change window, remove the temporary container staging file
with `docker exec "$caddy_container" rm -- "$caddy_stage"`.

## Transcript retention and backups

Before evaluation starts, verify the release's cleanup procedure and make sure
controlled backups, exports and snapshots have a disposal path. At closure,
revoke evaluation credentials through the release's offline CLI and record the
actual closure timestamp in UTC. With the verified release and offline settings,
run the following at closure and again by closure plus seven days. Set
`closed_at_utc` to the recorded ISO 8601 timestamp.

```bash
aca run --rm --no-deps -T --entrypoint python \
  -e ACA_ENVIRONMENT=development -e ACA_PROVIDER=fake -e ACA_PAID_CALLS_ENABLED=false \
  agent -m candidate_agent.ops purge-audit --evaluation-closed-at "$closed_at_utc"
```

Confirm due transcripts are removed and accounting and credential records
remain intact. Take access-restricted, encrypted, transactionally consistent
SQLite backups using the application's supported backup procedure or SQLite's
backup API. A copy of the live main file alone can omit WAL contents. By the
same deadline sanitize or securely dispose of controlled copies containing
transcripts, including backups and exports, and retain a consistent sanitized
copy for ledger recovery. SQLite row deletion alone may leave recoverable bytes
in free pages, WAL or snapshots. Coordinate any checkpointing, compaction and
storage-level disposal with the application owner and verify them before
evaluation. Record cleanup completion without transcript content.

## INF-01 local validation

Docker Compose v5.8.1 resolved the standalone project with synthetic settings.
Checks covered required interpolation values, raw private environment injection,
missing environment-file failure, the external proxy alias, no host port
bindings or Vouchers backend attachment, mount flags, resource limits and log
rotation. Git ignore checks and Bash syntax checks passed.

The active Caddyfile, main Compose file, main environment template, deployment
script and public health script matched the reviewed baseline byte for byte.
With synthetic Vouchers settings, the main Compose model was identical before
and after adding the standalone files. The staged Caddyfile comparison retained
every existing route block.

Docker daemon access was denied and no local Caddy binary was available.
Container startup, engine-level missing-bind behavior, Caddy syntax validation,
and live HTTP, network and TLS checks remain for the M6 runbook.
