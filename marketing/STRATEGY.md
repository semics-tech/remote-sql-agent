# Remote SQL Agent (rsagent) marketing strategy

_Written 2026-12-19. Owner: the OSS marketing chat. Results go in [RESULTS.md](./RESULTS.md) every week._

The question this plan answers: **do DBAs with segmented SQL Server estates want an outbound-only, self-hosted Agent job dashboard?** Nobody outside the project has visibly found it yet. The first job is to make it findable as the open-source answer to "manage Agent jobs across servers", then see whether anyone runs the demo. The decision date is **18 Jan 2027**.

## 1. Baseline (19 Dec 2026)

How each number was measured is in [RESULTS.md](./RESULTS.md#how-each-number-is-measured).

| Metric                                   | Today                                                      | Notes                                                                       |
| ---------------------------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------- |
| npm `@remote-sql-agent/worker`, 7 days    | 58                                                         | no release since 0.2.0 on 31 Jul, so a no-release week                      |
| npm, 30 days                             | 110                                                        | single days of 27, 12 and 10; most days 0 to 9 (19 Nov to 18 Dec)           |
| GitHub release asset downloads (all time) | 4                                                          | v0.1.0, v0.1.1, v0.2.0                                                      |
| Latest release                           | **0.2.0 (31 Jul 2026)**                                    | four and a half months of work since (security audit, demo stack, TLS proxy) is unreleased |
| GitHub stars / forks / watchers          | 0 / 0 / 0                                                  |                                                                             |
| GitHub views, 14 days                    | 2 views, 2 unique                                          |                                                                             |
| Referrers, 14 days                       | none                                                       |                                                                             |
| Clones, 14 days                          | 232, 62 unique                                             | CI and agents                                                               |
| Outside issues / PRs / discussions       | 0 / 0 / 0                                                  |                                                                             |
| Dependents                               | 0 outside this repo                                        |                                                                             |
| About box                                | description has an em dash; no homepage                    | topics are set                                                              |

**Honest reading:** two repo views in two weeks. The npm worker downloads (about 58 a week) come with no visits and no release, so they're mirrors or CI, not evaluators. This is a server product. The real adoption signal is someone running the demo or opening an issue, and today there's none. The README is strong (screenshots, a one-command demo, a security model), so the problem is that nobody has been pointed at it.

## 2. Who it's for

1. **DBAs and platform teams with many SQL Server instances across firewalled network segments**, who can't let a central tool reach in. "Outbound only" is the whole pitch.
2. **Teams priced out of commercial tools** (Idera SQL Enterprise Job Manager, SQL Sentry, ApexSQL Job) who want a free, self-hosted dashboard.
3. **Teams that tried MSX/TSX** (multiserver administration) and found it brittle across domains and firewalls, with no dashboard.

**Not for:** a single server (SSMS is enough), Azure SQL Database (no Agent), or teams that want a SaaS.

## 3. Positioning

**One line:** _Every SQL Server Agent job across your estate in one dashboard, and no inbound firewall rules._

Proof points:

1. **Outbound-only workers** (mTLS or an API key over TLS), so no inbound ports on database segments.
2. **A one-command demo** (`docker compose -f deploy/docker-compose.demo.yml up`) with a populated estate.
3. **Drift detection, cross-server search inside job steps, and audited changes** that sync back down.
4. **Published security model**: threat model, security audit and architecture docs.
5. Apache-2.0 and self-hosted.

**Against the alternatives:**

| Alternative                           | What it is                                    | Our honest line                                                                                   |
| ------------------------------------- | --------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| MSX/TSX (built in)                    | Master server pushes jobs to target servers   | Free, built in, and targets poll the master, so it is outbound only too. It only covers jobs authored on the master, with no dashboard, drift view or search. (Corrected 2 Jan: we used to say the master must reach targets.)                    |
| Central Management Servers (built in) | Run queries against groups of servers in SSMS | Needs inbound reach. No history view or drift detection.                                          |
| Idera SQL Enterprise Job Manager      | Commercial web console for Agent jobs         | Mature and paid, and it connects in to the instances. rsagent is free and outbound only.           |
| SQL Sentry / ApexSQL Job              | Commercial monitoring and job tools           | Broader monitoring. rsagent does Agent jobs only, self-hosted, with no inbound access.             |

## 4. Channels worth trying

| Channel                                                       | Why                                                                                         | Cost                         | Note                                                                    |
| ------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | ---------------------------- | ----------------------------------------------------------------------- |
| **Release 0.3.0**                                             | Months of unreleased work. A release gives every other channel something current to point at | dev routine                  | Raised as an issue for the dev routine.                                 |
| **About box**: description without the em dash, a homepage   | Free; feeds GitHub search and AI crawlers                                                    | free                         |                                                                         |
| **`docs/compare.md`** (MSX/TSX, CMS and commercial tools)      | Targets "MSX TSX alternative" and "manage SQL Agent jobs across servers"                     | a docs PR                    | Honest gaps first.                                                      |
| **awesome-selfhosted** (via awesome-selfhosted-data)          | The directory for self-hosted software. First release was more than 4 months ago, so it's eligible | one PR (Oli's yes)           | **Dropped 21 Dec:** its rules bar AI agents from opening PRs or writing entries.                         |
| **NajiElKotob/Awesome-SQLServer**                             | Maintained SQL Server list                                                                   | one PR (Oli's yes)           | **Dropped 21 Dec:** 0 of 6 outside PRs merged since March.                             |
| **r/SQLServer, SQLServerCentral, dbatools Slack**             | Where DBAs talk                                                                              | Oli's accounts (parked)      | Parked.                                                                 |
| **Cross-link from tsqltap**                                   | Same audience                                                                                | free                         | rsagent already links tsqltap; add the link back.                       |

## 5. Four-week plan (21 Dec 2026 to 17 Jan 2027)

| #   | Week   | Experiment                                                                | Metric                                     | Target by 18 Jan                        |
| --- | ------ | ------------------------------------------------------------------------- | ------------------------------------------ | --------------------------------------- |
| R1  | 21 Dec | About box fixed; issue for a 0.3.0 release; tsqltap links back            | done                                       | all done                                |
| R2  | 28 Dec | `docs/compare.md`                                                         | page live; search rank later               | live                                    |
| R3  | 4 Jan  | Both list PRs dropped 21 Dec; find one directory that accepts us          | merged; referrers                          | 1 listing live                          |
| R4  | 11 Jan | Search check: "MSX TSX alternative", "manage SQL Agent jobs multiple servers" | rank (Google, signed out)                | repo or docs in the top 30              |

### The decision on 18 Jan

Signs of traction (any two): 5 or more stars; 25 or more unique visitors in a 14-day window; one outside issue, discussion or PR; demo or install questions from anyone outside. If none move, rsagent stays an internal tool with a light monthly check.
