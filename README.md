<div align="center">

# Remote SQL Agent

**Manage SQL Server Agent jobs across every server you own — without opening a single inbound port.**

[![CI](https://github.com/semics-tech/remote-sql-agent/actions/workflows/ci.yml/badge.svg)](https://github.com/semics-tech/remote-sql-agent/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![npm](https://img.shields.io/npm/v/@remote-sql-agent/worker.svg)](https://www.npmjs.com/package/@remote-sql-agent/worker)
[![Node](https://img.shields.io/badge/node-%E2%89%A524-brightgreen.svg)](https://nodejs.org)

[Quick start](docs/quick-start.md) ·
[Capabilities](docs/capabilities.md) ·
[Security](docs/security.md) ·
[FAQ](docs/faq.md) ·
[Roadmap](docs/migration.md)

</div>

---

## Screenshots

Captured from the [one-command demo stack](docs/demo.md).

| | |
|---|---|
| ![Estate grid: every instance, worker state and failures at a glance](docs/screenshots/1-estate-grid.png) | ![Job history with step-level failure detail](docs/screenshots/2-failed-job-history.png) |
| **Estate grid.** Every instance, worker state and running jobs. | **Failed job history.** Run and step detail, including retries. |
| ![Cross-server search by text inside job step bodies](docs/screenshots/3-cross-server-search.png) | ![Version history with a step diff](docs/screenshots/4-drift-diff.png) |
| **Cross-server search.** Find a job by text inside any step. | **Drift diff.** An on-server edit shown against the previous version. |
| ![Workers and their capability ceilings](docs/screenshots/5-workers-capabilities.png) | |
| **Workers.** What each worker can actually do. | |

## Why this exists

rsagent exists because our team runs multiple on-premise SQL Server Agent
instances, and managing them one by one is very difficult.

## The problem

You have 50 SQL Servers across half a dozen firewalled network segments. To see
why a job failed last night you RDP into a box and open SSMS. To check whether
anyone still runs that decommissioned feed, you open 50 boxes.

The usual answers each leave a gap. Central Management Servers, and tools that
connect in to each instance, need a route *into* every segment. MSX/TSX doesn't:
its target servers poll the master. But it only covers jobs you author on the
master, and it has no dashboard, drift detection or search across servers.
See [how the options compare](docs/compare.md).

## The approach

A small worker runs next to each SQL Server and dials **outbound** to a central
control plane. It mirrors the local Agent — jobs, steps, schedules, operators,
alerts, history and logs — into a dashboard that gives you an SSMS-shaped view
of every server at once. Authorised changes sync back down.

```
  Segment A                Segment B                 Segment C
 ┌──────────┐             ┌──────────┐              ┌──────────┐
 │ SQLPROD1 │             │ SQLPROD2 │              │ SQLPROD3 │
 │ ┌──────┐ │             │ ┌──────┐ │              │ ┌──────┐ │
 │ │Worker│ │             │ │Worker│ │              │ │Worker│ │
 │ └──┬───┘ │             │ └──┬───┘ │              │ └──┬───┘ │
 └────┼─────┘             └────┼─────┘              └────┼─────┘
      │  outbound only, mTLS or API key over TLS         │
      └──────────────────┬─────┴──────────────────────────┘
                         ▼
                 ┌───────────────┐        ┌──────────┐
                 │ Control plane │───────▶│ Postgres │
                 └───────┬───────┘        └──────────┘
                         │ HTTPS
                    ┌────▼────┐
                    │Dashboard│
                    └─────────┘
```

**No inbound firewall rules. No listening socket on any SQL host.**

### SQL Agent still runs your jobs

The worker never executes a job. It reads `msdb` and, when permitted, calls the
documented Agent stored procedures — the same ones SSMS calls. Stop the worker
and every job keeps running on schedule. Uninstall it and nothing changes except
that you lose the central view.

Zero migration, zero lock-in.

---

## What you get

**See the estate.** Every instance, its jobs, run history with step-level detail
and messages, and live activity — in one grid.

**Catch drift.** Someone edits a job in SSMS at 2am? It appears as a new version,
flagged, with a diff. Drift is expected and surfaced, never silently overwritten.

**Search across every server.** *"Which servers still reference `LEGACYFIN01` in
a job step?"* — full-text across every step body on every instance. SSMS cannot
answer this at any price.

**Change things safely.** Enable, disable, start, stop, and edit jobs with a
Monaco T-SQL editor. Every change is signed, capability-checked, conflict-checked
and audited, with a second-approver rule on job edits.

**Prove what happened.** Every sign-in, change and worker session is recorded and
exportable to any OpenTelemetry backend.

**Least privilege throughout.** Read-only by default. Write capability is opt-in
per worker *and* per capability, and the worker enforces its own ceiling from
local config — so a compromised control plane still cannot make a read-only
worker write.

---

## Try it in one command

> **Demo only, not for production.** Throwaway passwords, a self-signed
> certificate, and everything bound to `127.0.0.1`.

With Docker Desktop set to **4 GB of memory or more**:

```bash
git clone https://github.com/semics-tech/remote-sql-agent && cd remote-sql-agent
docker compose -f deploy/docker-compose.demo.yml up
```

Open <http://localhost:8080> and sign in as `admin` / `rsagent-demo`. SQL Server
(with Agent and fixture jobs), the control plane and a pre-enrolled worker are
already running. Then edit a job behind its back and watch the drift badge
appear:

```bash
docker compose -f deploy/docker-compose.demo.yml run --rm drift
```

SQL Server 2022 is amd64 only. On Apple Silicon, turn on **Use Rosetta for
x86_64/amd64 emulation on Apple Silicon** in Docker Desktop (Settings >
General), and allow 60 to 90 seconds for the first start. Under plain QEMU
emulation `sqlservr` fails with `Invalid mapping of address ... in reserved
address space below 0x400000000000` and exits 1. `Exited (137)` means not
enough memory. Details, memory budget and troubleshooting: **[docs/demo.md](docs/demo.md)**.

---

## Install

Full walkthrough: **[docs/quick-start.md](docs/quick-start.md)** — about 30
minutes, most of it waiting for containers. Where to run it, what it costs, and
the two constraints that decide both: **[docs/deployment.md](docs/deployment.md)**.

### Control plane

No checkout needed — it ships as an image. On any host with Docker:

```bash
mkdir -p rsagent && cd rsagent
BASE=https://raw.githubusercontent.com/semics-tech/remote-sql-agent/main/deploy
curl -fsSLO $BASE/docker-compose.yml
curl -fsSLO $BASE/Caddyfile
curl -fsSL  $BASE/.env.example -o .env
```

Edit that new `.env` file before starting: at minimum set `RSAGENT_PUBLIC_URL`
(the `https://` address workers will dial) and `POSTGRES_PASSWORD`.

Put a TLS certificate for the hub in `./tls` **before** the first start. The
control plane refuses to start without one: mTLS needs it to exist at all, and
in token mode it is the only thing keeping a worker's API key off the wire in
clear. From a checkout, `pnpm dev:cert <hostname>` writes a self-signed one for
a lab.

```bash
docker compose --profile tls up -d        # with automatic HTTPS
```

Or hand [`deploy/cloud-init.yaml`](deploy/cloud-init.yaml) to a fresh VM as
user-data and it does all of the above on first boot.

The image is published to both registries, same digest:

```bash
docker pull techsemics/remote-sql-agent:latest
docker pull ghcr.io/semics-tech/remote-sql-agent/control-plane:latest
```

On first boot it creates an administrator and prints a generated password
**once** — copy it from the log.

### Worker

Generate a single-use enrolment token in the dashboard
(**Administration → Workers**), then on the SQL Server host:

```powershell
.\install.ps1 -ControlPlane rsagent.corp.example.com:8443 `
              -EnrolmentToken rsen_xxxxxxxxxxxx `
              -CaCertPath C:\certs\corp-ca.pem
```

Workers authenticate with an mTLS client certificate by default. There is no
certificate authority to set up — the control plane runs its own — and no
rotation to schedule: the worker renews its own certificate at half its
lifetime. On Azure or Arc-enabled hosts, `-AuthMode entra` stores no credential
on the host at all. Pick the mode when you mint the token; the dashboard's
install command carries the matching flag. See
[docs/authentication.md](docs/authentication.md).

SQL Server on Linux, or a host with nothing installed on it — download the
executable for the platform from
[Releases](https://github.com/semics-tech/remote-sql-agent/releases). One file,
no Node, no dependencies:

```bash
curl -fsSLO https://github.com/semics-tech/remote-sql-agent/releases/latest/download/rsagent-worker-linux-x64
chmod +x rsagent-worker-linux-x64
./rsagent-worker-linux-x64 enrol --token rsen_xxxxxxxxxxxx /etc/rsagent/worker.yaml
./rsagent-worker-linux-x64 /etc/rsagent/worker.yaml
```

Or, on a host that already has Node 24:

```bash
npm install -g @remote-sql-agent/worker
rsagent enrol --token rsen_xxxxxxxxxxxx /etc/rsagent/worker.yaml
rsagent /etc/rsagent/worker.yaml
```

Every release asset is listed in `SHA256SUMS` and carries a build attestation,
so a download can be traced back to the workflow run that produced it:

```bash
gh attestation verify rsagent-worker-linux-x64 --repo semics-tech/remote-sql-agent
```

### SQL Server permissions

Read-only mirroring needs one role and a set of table grants:

```sql
USE [msdb];
CREATE USER [CORP\SQLAGENT-SVC] FOR LOGIN [CORP\SQLAGENT-SVC];
ALTER ROLE [SQLAgentReaderRole] ADD MEMBER [CORP\SQLAGENT-SVC];
```

```bash
sqlcmd -S localhost -E -i deploy/sql/worker-permissions.sql
```

The role grants EXECUTE on the `sp_help_*` procedures, not SELECT on the tables
under them — and the worker reads those directly. Skip the second step and the
login browses jobs happily in SSMS, then fails in the worker with a permission
error on `sysjobhistory`.

Add `SQLAgentOperatorRole` only when you want the worker to make changes; that
one really is just the role. **Never grant `sysadmin`.**

---

## Capabilities

A worker's effective capability is the **intersection** of two independently
controlled sets:

```
   server-side grant  ∩  worker-side ceiling  =  what it will do
   (dashboard)           (worker.yaml)
```

The worker computes this itself, from its own config, on every session. A site
that pins `maxCapability: readOnly` has a worker that cannot be made to write
**even if the control plane is fully compromised**.

| Tier | Adds | Typical use |
|---|---|---|
| `readOnly` | observe | **Default.** Visibility, history, drift, search |
| `operate` | toggle, start/stop | On-call restarts a failed job without an RDP session |
| `schedule` | schedule edits | Schedules managed centrally |
| `full` | job and operator edits | Jobs authored from the dashboard |

`job.write` is effectively remote code execution on a database server — a job
step runs T-SQL, PowerShell or CmdExec. Choose deliberately;
[docs/capabilities.md](docs/capabilities.md) walks through it.

---

## Sign-in

Microsoft Entra ID (app-role mapping), local accounts, or both. Keeping both
leaves a break-glass administrator when the IdP is unreachable.

| Entra app role | Dashboard role | Can |
|---|---|---|
| `rsagent.viewer` | Viewer | Read everything |
| `rsagent.operator` | Operator | + enable/disable, start/stop |
| `rsagent.editor` | Editor | + edit schedules and jobs (subject to approval) |
| `rsagent.admin` | Admin | + workers, users, approvals, audit |

Setup: [docs/authentication.md](docs/authentication.md).

---

## Documentation

| | |
|---|---|
| [quick-start.md](docs/quick-start.md) | Nothing to a working estate view |
| [capabilities.md](docs/capabilities.md) | What a worker may do, and how to choose |
| [notifications.md](docs/notifications.md) | Alerting to email, Slack, Teams or a webhook |
| [authentication.md](docs/authentication.md) | Entra sign-in, worker auth, audit export |
| [security.md](docs/security.md) | What is enforced, and a deployment checklist |
| [threat-model.md](docs/threat-model.md) | Scenarios, mitigations, residual risk |
| [compare.md](docs/compare.md) | Against MSX/TSX, Central Management Servers and dbatools |
| [faq.md](docs/faq.md) | Including "does this replace SQL Agent?" (no) |
| [migration.md](docs/migration.md) | Roadmap, known gaps, upgrade path |
| [releasing.md](docs/releasing.md) | Cutting a release to npm, Docker Hub and GitHub |
| [remote-sql-agent-architecture.md](docs/remote-sql-agent-architecture.md) | The original design spec |

---

## Status

All six milestones of the architecture spec are implemented, with a test suite
that includes an integration suite that drives a real worker against a real SQL
Server: starting jobs and waiting for their step-level history, editing a job the
way SSMS would and asserting drift attribution, and proving round-trip
fidelity — a definition sent from the dashboard is byte-for-byte identical when
read back from `msdb`.

Version `0.x`: breaking changes may land in minor versions until `1.0`.

Known gaps — no control-plane HA, manual certificate rotation, no MSI — are
tracked with impact and effort in [docs/migration.md](docs/migration.md).

---

## Development

Requires Node.js 24+, pnpm 10+ and Docker.

```bash
pnpm install
pnpm dev:up          # Postgres + SQL Server 2022 with Agent enabled
pnpm dev:seed        # ~10 varied fixture jobs
```

> The SQL Server image is amd64 and runs under emulation on Apple Silicon.
> Allow 60–90s for it to become healthy, and give Docker at least 6 GB. Below
> that it is the container the kernel picks first: `docker ps -a` shows
> `Exited (137)`, and everything downstream looks like a connection bug instead.

**Three long-running processes**, one terminal each. All three are needed: the
control plane serves the API, the worker is what actually talks to SQL Server,
and without it the dashboard is an empty estate.

```bash
# 1. Control plane — API on :8080, worker hub on :8443
pnpm dev:server

# 2. Dashboard — http://localhost:5173, proxies /api to :8080
pnpm dev:dashboard

# 3. Worker — listens on nothing; dials out to the hub
pnpm dev:worker
```

### Signing in

The dashboard asks for credentials in development too. There is deliberately no
local bypass: an authentication switch that can be turned off is one that
eventually ships turned off, and every RBAC path in the product hangs off having
a real signed-in user with a real role.

`pnpm dev:server` instead fixes the bootstrap password to something you already
know, by setting `RSAGENT_BOOTSTRAP_ADMIN_PASSWORD`:

```
username: admin
password: rsagent-dev
```

That only applies on first boot, when the database has no users yet. If you have
an older dev database — or you changed the password and forgot it:

```bash
pnpm dev:reset-admin
```

It refuses to touch anything but a database on `localhost`.

In a real deployment neither exists: the control plane generates a password on
first boot and prints it **once**.

### Enrolling the dev worker

The worker needs enrolling before step 3 works. Sign in, then **Estate → Add a
worker** for a token:

```bash
pnpm dev:enrol --token rsen_xxxxxxxxxxxx
```

That writes `packages/worker/run/worker.key` (the credential) and
`credential.key` (the key SQL credentials are encrypted to). Delete either and
the worker cannot reconnect — rotate a new one from **Administration → Workers**.

### Letting the dev worker make changes

Two gates, and **both** must allow it — see [capabilities.md](docs/capabilities.md):

1. **Administration → Workers → Manage** — tick the capabilities to grant.
2. `deploy/worker.dev.yaml` — raise `maxCapability` from `readOnly`.

`maxCapability` is read **once at startup**, so restart the worker afterwards;
reconnecting re-sends the old value. Confirm it took by looking for
`capabilities` in the worker's `Worker ready` log line, or the "Can actually do"
column in Administration.

> Two worker processes sharing one credential supersede each other in a loop —
> each connect kicks the other off. If capability changes appear to be ignored,
> or the estate flickers, check for a stray worker before anything else.

```bash
pnpm test              # unit + integration
pnpm test:unit         # no containers needed beyond Postgres
pnpm lint
pnpm typecheck
pnpm proto:check       # fails if generated protobuf has drifted
```

### See drift detection work

Edit a job the way a DBA would, directly in SQL:

```bash
docker exec rsagent-dev-sqlserver-1 /opt/mssql-tools18/bin/sqlcmd \
  -S localhost -U sa -P 'RsAgent_Dev_Pass123' -C -Q "
EXEC msdb.dbo.sp_update_jobstep
    @job_name = N'RSAgent Fixture - Heartbeat Log', @step_id = 1,
    @command = N'EXEC dbo.usp_LogMaintenance @Source = N''Heartbeat'', @Message = N''Edited in SSMS'';';"
```

Within the poll interval the job shows a **drift** badge, and its Versions tab
has a new `on-premise edit` version with a diff of the changed step body.

### Layout

```
packages/protocol     .proto contracts, JobDefinition.v1 schema, canonical
                      hashing, schedule codec, capability model  [published]
packages/worker       Node daemon: msdb reader/writer, outbox, gRPC   [published]
packages/server       Control plane: gRPC hub, Postgres, REST API      [container]
packages/dashboard    React SPA                          [built into container]
deploy/               Dockerfile, Compose, installers, dev stack
docs/                 everything above
```

The `.proto` files are the single source of truth for the wire contract.
Generated output is checked in so no contributor needs a protoc toolchain, and
CI fails if it drifts.

Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md). Security issues:
[SECURITY.md](SECURITY.md), please do not open a public issue.

---

## Running it across a large estate?

If you are evaluating this for a real estate — dozens of instances, a security
review to get through, or a need for control-plane HA, an MSI installer or a
support commitment — [start a discussion](https://github.com/semics-tech/remote-sql-agent/discussions/new?category=general)
and say what you need. It shapes what gets built next.

---

## From the same team

[tsqltap](https://github.com/semics-tech/tsqltap) — unit tests for T-SQL (`pip install tsqltap`).

---

## Licence

[Apache 2.0](LICENSE). Fully open source, no open-core split.
