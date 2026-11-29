# Cloud environment smoke test

November 29, 2026

## GitHub access

- **Pass** — Read `refs/heads/main` from `origin` using `git ls-remote`. Its commit matched the local checkout at `b821caaf3553957151a0b8ab93bb25cf2e7bcc74`. [Project repository](https://github.com/ldu0893/civ6-ai)
- **Pass** — The Better Balanced Game GitHub page returned HTTP 200, and `git ls-remote` returned `02fe6f5f9d009aad6325d8fae5126c3a206d70c9` for `refs/heads/main`. [BBG mod repository](https://github.com/CivilizationVIBetterBalancedGame/BetterBalancedGame)

## Available resources

| Resource | Result |
| --- | --- |
| CPU | 5 logical CPUs visible (AMD EPYC 9V45). The container CPU quota permits 4 CPUs' worth of runtime. |
| RAM | 32 GiB container memory limit and approximately 32 GiB reported available by `free -h` at test time. |
| Disk | 60 GiB available on the 63 GiB workspace filesystem (rounded values from `df -h`). |
| Python | Python 3.12.14 |

## Repository inventory

The existing checkout entries are listed below, including hidden Git directories. The inventory was captured before this report was created.

```text
.git/
.git/FETCH_HEAD
.git/HEAD
.git/codex-index-refresh.lock
.git/codex-index-refresh.log
.git/config
.git/description
.git/hooks/
.git/hooks/applypatch-msg.sample
.git/hooks/commit-msg.sample
.git/hooks/fsmonitor-watchman.sample
.git/hooks/post-update.sample
.git/hooks/pre-applypatch.sample
.git/hooks/pre-commit.sample
.git/hooks/pre-merge-commit.sample
.git/hooks/pre-push.sample
.git/hooks/pre-rebase.sample
.git/hooks/pre-receive.sample
.git/hooks/prepare-commit-msg.sample
.git/hooks/push-to-checkout.sample
.git/hooks/sendemail-validate.sample
.git/hooks/update.sample
.git/index
.git/info/
.git/info/exclude
.git/logs/
.git/logs/HEAD
.git/logs/refs/
.git/logs/refs/heads/
.git/logs/refs/heads/work
.git/objects/
.git/objects/b8/
.git/objects/b8/21caaf3553957151a0b8ab93bb25cf2e7bcc74
.git/objects/e6/
.git/objects/e6/9de29bb2d1d6434b8b29ae775ad8c2e48c5391
.git/objects/f9/
.git/objects/f9/3e3a1a1525fb5b91020da86e44810c87a2d7bc
.git/objects/info/
.git/objects/pack/
.git/refs/
.git/refs/heads/
.git/refs/heads/work
.git/refs/tags/
README.md
```
