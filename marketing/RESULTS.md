# Remote SQL Agent marketing results log

One entry per week, newest first. Record the numbers the same way each time (commands below), say what was posted where, and compare against [STRATEGY.md](./STRATEGY.md)'s targets. Record misses as honestly as hits.

## How each number is measured

```bash
# npm (only the worker is published)
curl -s https://api.npmjs.org/downloads/point/last-week/@remote-sql-agent/worker
curl -s "https://api.npmjs.org/downloads/range/<from>:<to>/@remote-sql-agent/worker"
npm view @remote-sql-agent/worker time --json      # release dates, to discount release-day spikes
gh api repos/semics-tech/remote-sql-agent/releases --jq '.[]|"\(.tag_name) \([.assets[].download_count]|add)"'

# GitHub (14-day rolling windows: record every week or the data is lost)
gh api repos/semics-tech/remote-sql-agent --jq '{stars:.stargazers_count,forks:.forks_count,watchers:.subscribers_count}'
gh api repos/semics-tech/remote-sql-agent/traffic/views --jq '{count,uniques}'
gh api repos/semics-tech/remote-sql-agent/traffic/popular/referrers
gh issue list -R semics-tech/remote-sql-agent --state all --search "created:>=<date> -author:app/dependabot -author:semics-tech"

# Search rank: Google signed out for "MSX TSX alternative", "manage SQL Server Agent jobs multiple servers"
```

## Week 2: Mon 28 Dec 2026

**Numbers**

| Metric                          | Value                                      | vs week 1                                |
| ------------------------------- | ------------------------------------------ | ---------------------------------------- |
| npm worker, 21 to 27 Dec        | 252 (197, 15, 9, 11, 4, 8, 8)              | 51. Release week (0.3.0 on 21 Dec), not comparable |
| npm worker, 22 to 27 Dec (after release day) | 55 in 6 days                  | about the same as before the release     |
| Stars / forks / watchers        | 0 / 0 / 0                                  | no change                                |
| GitHub views, 14 days           | 11 views, 9 unique (6 on 21 Dec, 4 views from 2 people on 26 Dec) | 2 / 2             |
| Referrers, 14 days              | **Bing 2, Google 1**, github.com 1         | none before                              |
| Outside issues / PRs            | 0 / 0                                      | no change                                |

**Honest read**

- The first search referrals: 3 visitors from Bing and Google. That's very small, but it's the first time anyone has arrived from a search. Visitors looked at the screenshots and `docs/deployment.md`, which is what an evaluator would read.
- No stars yet.

**Against the plan**

- `docs/compare.md`: **not written.** Slipped a week.
- A replacement list for R3: **not looked for.**

**Next (28 Dec to 3 Jan)**

1. Write `docs/compare.md`, since search traffic has started and that page targets the phrases people search for.
2. Find one list or directory that merges outside entries and accepts them from us, and check its contributing guide first.

## Week 1: first check (Mon 21 Dec 2026)

Two days after the baseline, so this is a first reading, not a result.

**Numbers**

| Metric                              | Value                           | vs baseline  |
| ----------------------------------- | ------------------------------- | ------------ |
| npm worker, 14 to 20 Dec (no release) | 51 (27, 0, 9, 8, 5, 1, 1)       | 58           |
| Latest release                      | **0.3.0** (21 Dec)              | was 0.2.0    |
| Stars / forks / watchers            | 0 / 0 / 0                       | no change    |
| GitHub views, 14 days               | 2 views, 2 unique               | no change    |
| Referrers, 14 days                  | none                            | no change    |
| Outside issues / PRs                | 0 / 0                           | no change    |

**Honest read**

- Nothing has moved, and nothing was expected to in two days. One day (27) is half the downloads.
- Next week's npm figure will include the 0.3.0 release, so it can't be compared with this one.

**Against the plan**

- R1: 0.3.0 shipped (#191, #192), the description is fixed, and tsqltap's README already links here. There's still no homepage in the About box, because there's no site to point it at.
- R3: **both lists are dropped.** awesome-selfhosted's contributing guide says AI agents must not open PRs or write entries, so this chat can't do it. Awesome-SQLServer has merged none of its six outside PRs since March.

**Next (21 to 27 Dec)**

1. Write `docs/compare.md`: MSX/TSX, Central Management Servers and the commercial tools, with our gaps first.
2. Look for a replacement for R3: a directory or list that merges outside entries and accepts them from us.

## Week 0: baseline (Sat 19 Dec 2026)

**Numbers**

| Metric                               | Value                                                  |
| ------------------------------------ | ------------------------------------------------------ |
| npm worker, 12 to 18 Dec (no release) | 58                                                     |
| npm worker, 30 days                  | 110                                                    |
| npm daily, 12 to 18 Dec              | 6, 3, 27, 0, 9, 8, 5                                   |
| Release asset downloads, all time    | 4                                                      |
| Latest release                       | 0.2.0, 31 Jul 2026                                     |
| Stars / forks / watchers             | 0 / 0 / 0                                              |
| GitHub views, 14 days                | 2 views, 2 unique                                      |
| Referrers, 14 days                   | none                                                   |
| Clones, 14 days                      | 232, 62 unique (CI and agents)                         |
| Outside issues / PRs / discussions   | 0 / 0 / 0                                              |

**Honest read**

- Nobody is finding the repo: 2 visits in 14 days. The npm downloads come with no visits and no release, so they aren't evaluators.
- The product side is in good shape for a first push (screenshots, one-command demo, security docs). What's missing is any pointer to it, and a current release.

**Next (21 to 27 Dec)**

1. Fix the About box (remove the em dash, add a homepage).
2. Raise a 0.3.0 release with the dev routine.
3. Add the tsqltap → rsagent cross-link.
