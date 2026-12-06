# AI Candidate Agent infrastructure

The recruitment demonstration uses the existing VPS and Caddy, with a separate
Compose project and dedicated bridge. Portfolio, Vouchers and Moja Biblioteka
retain their existing configuration. The root Caddyfile is unchanged until
explicit activation.

## Application release and prerequisites

Use the reviewed application release
[`b5a14f3c172fda6185abaa6ad4091ac71651fc36`](https://github.com/kamilloo/AI-Candidate-Agent/commit/b5a14f3c172fda6185abaa6ad4091ac71651fc36).
The [M6A release runbook](https://github.com/kamilloo/AI-Candidate-Agent/blob/b5a14f3c172fda6185abaa6ad4091ac71651fc36/docs/M6A_RELEASE.md)
is the authoritative procedure for provider attestations, paid configuration,
ledger transition, single-use startup, credentials, acceptance and retention.

The owner confirmed Paid Services, USD 5 prepaid balance, disabled automatic
reload and USD 5 project cap. These are owner attestations, not automatic
verification. Eight paid attempts permanently reserve USD 0.50 each; the
USD 5 application budget is not an absolute provider billing guarantee.

The owner preflight reported x86_64, Docker 29.8.2, Compose 5.6.0,
Caddy 2.11.7, 516 MiB available RAM, 11 GB free disk and no active swapping
in the sampled interval. All six existing health checks returned HTTP 200.
Retain 256 MiB RAM and 0.5 CPU initially, pending actual runtime measurements.

## Dedicated network

The proposed subnet 172.30.114.0/28 did not overlap reported routes.
Recheck before creating it. Run on the VPS during the approved change window:

```bash
docker network ls
ip route
docker network create --driver bridge --subnet 172.30.114.0/28 aca-reviewer
docker network connect --ip 172.30.114.2 aca-reviewer kamilpietka-devops-caddy-1
docker network inspect aca-reviewer
```

If the network already exists, inspect it instead of creating it again.
Verify only Caddy and, after deployment, the candidate agent are members.
Caddy retains its existing web network; the root Compose declaration ensures
the dedicated attachment persists on future recreation. Do not recreate the
main stack merely to attach the running Caddy container. The agent publishes
no host ports. Its trusted peer must be 172.30.114.2 and its public Host must
match ai-candidate-agent.kamilpietka.dev. Proxy header interpretation is disabled
in the app launcher. Do not expose Caddy's admin port.

## Image and private inputs

Build the pinned application revision using its Dockerfile. Verify the image
identity and x86_64 architecture. The image runs UID/GID 10001, one worker
via the paid launcher; verify host ownership mapping before provisioning.
The Compose service disables restart, allows 80 seconds to stop, mounts a
read-only root filesystem with /tmp tmpfs, drops capabilities and keeps
the existing resource limits and log rotation.

Use /opt/ai-candidate-agent/private for the owner-only literal runtime .env
and compose.env (0600), and candidate.yaml (0400, mapped agent ownership).
Use /opt/ai-candidate-agent/data (0700, mapped agent ownership) for agent.db,
sidecars and startup authorization. Restrict parent directory access to the
authorized operator and Docker daemon. Keep credentials and inputs out of Git
and shell output. Docker administrators can inspect container environments.

The compose.env must specify the approved image, ACA_PROXY_NETWORK=aca-reviewer,
ACA_UID=10001 and ACA_GID=10001. The runtime .env must follow the pinned M6A
runbook, including ACA_CADDY_PEER_IP=172.30.114.2; do not retain Free-tier flags.
Compose supplies the database and profile paths.

## Existing ledger transfer and transition

Stop the local demo and keep it stopped. Transfer the unchanged approved YAML
and a consistent SQLite backup over authenticated SSH, with restricted
permissions. Do not copy only a live SQLite main file. Check both stop
indicators before transfer; preserve any marker and halt if stopped.
Verify the approved profile SHA-256 and historical ledger totals on the VPS:
one lifetime attempt, 50,000 synthetic units, no stop. Do not initialize a
fresh ledger or maintain two usable copies. Retain the source only as a
protected historical backup subject to retention.

From /opt/kamilpietka-devops use the scoped wrapper:

```bash
unset ACA_IMAGE ACA_PROXY_NETWORK ACA_UID ACA_GID
aca() {
  docker compose --env-file /opt/ai-candidate-agent/private/compose.env \
    -f ai-candidate-agent/compose.yml -p ai-candidate-agent "$@"
}
owner_ops() {
  aca run --rm --no-deps -T --entrypoint python agent -m candidate_agent.ops "$@"
}
aca config --quiet
owner_ops inspect-ledger --legacy
```

Require separate owner approval for the actual one-way ledger transition.
Use the pinned runbook for the protected backup, transaction and independent
historical row comparison. Never reset counters, remove stop markers or
restore stale ledger state.

## Startup and routing

Follow the pinned runbook to issue a fresh single-use startup authorization
with all four billing attestations, then start only the agent. Verify worker
active, no restart policy, no published ports and unchanged reservations.
Do not use aca restart agent: every clean restart needs fresh authorization.
An unclean exit leaves startup blocked; investigate without clearing state.

Stage the complete active Caddyfile with only the candidate block from
ai-candidate-agent/Caddyfile.example appended. The verified host bind source
is /opt/kamilpietka-devops/Caddyfile. Preserve every unrelated route and
confirm mounted bytes match before changes. Validate the staged config
inside Caddy, write through the existing host inode (not atomic rename),
compare mounted bytes again, validate and gracefully reload. Keep a protected
previous copy. Activate DNS and TLS only in the approved release window.
Use hostname-specific cache bypass and abuse protection, and verify origin TLS
before enabling Cloudflare Full (strict); do not change unrelated zone settings.

Check /v1/health via origin and public HTTPS, unauthenticated /v1/access
returns 401, direct agent access is rejected and port 8000 is not published.
Verify Cache-Control: no-store. Re-run ./scripts/health-check.sh, inspect
container memory, CPU, OOM status and swap activity. Read-only checks must
not consume attempts. Use the approved three owner acceptance requests
before issuing the five-attempt reviewer credential.

## Rollback and retention

Stop only the candidate service. Restore only its route and DNS settings
(or the complete protected previous Caddyfile if no other changes intervened)
using the same inode-preserving validation and reload procedure. Recheck
existing services. Keep the current database, sidecars and stop marker;
legacy images cannot open the transitioned schema. Do not roll back accounting
or restart without fresh authorization.

Follow the pinned runbook for credential revocation, actual evaluation closure,
audit purge, checkpoint and compaction. Remove controlled transcript backups,
exports and credential handoff files by the seven-day post-closure deadline.
Google retention is separate. Keep private files and backups access-restricted.

## Verification status

INF-01 was verified with synthetic Compose settings and Bash checks; runtime
Docker and Caddy checks were deferred. M6A application verification reported
534 passing tests and offline Compose resolution. Actual image build, engine
network behavior, Caddy validation, TLS and paid inference remain deployment
checks. This infrastructure update does not activate the root Caddyfile or
run any deployment commands.
