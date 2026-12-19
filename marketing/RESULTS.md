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
