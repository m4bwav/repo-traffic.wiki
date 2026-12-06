# repo-traffic

GitHub shows each repository's traffic (views, clones, referrers, popular pages) for 14 days and then drops it. repo-traffic is a command-line tool that saves that traffic to files before it goes, together with stars, forks, release downloads and download counts from npm, NuGet and PyPI. It is one Python file (Python 3.9 or later, standard library only) and reads GitHub through the [GitHub CLI](https://cli.github.com/) (`gh`). It is not a service or a dashboard. Each run writes CSV, JSON and markdown files into a data folder on your machine, and the history grows as long as it runs at least every 14 days.

```sh
pipx install repo-traffic
```

The smallest run needs only `gh`, logged in. In an empty folder, with no settings file, it reads every repository of the logged-in account and prints the summary tables:

```console
$ repo-traffic
## Unique cloners, last 14 days

| # | Repo | Unique cloners | Clones |
|---|---|---|---|
| 1 | alpha-lib | 5 | 8 |
| 2 | beta-tool | 1 | 2 |
| 3 | gamma-private | 1 | 2 |
| 4 | delta-empty | 0 | 0 |

## Unique visitors, last 14 days

| # | Repo | Unique visitors | Views |
|---|---|---|---|
| 1 | alpha-lib | 5 | 24 |
| 2 | gamma-private | 5 | 8 |
| 3 | beta-tool | 5 | 5 |
| 4 | delta-empty | 0 | 0 |

## GitHub release asset downloads, all time

| # | Repo | Downloads |
|---|---|---|
| 1 | alpha-lib | 9 |
$ echo $?
0
```

Afterwards the folder holds:

```text
data/
  daily.csv
  downloads.csv
  repos.csv
  run.log
  snapshots/
    2026-10-08/
      github.json
      packages.json
      summary.md
```

Every account, repository and package name on this wiki is invented. The examples ran against repo-traffic 1.0.0b1 installed from PyPI, with stand-ins for GitHub and the registries, so no real account was read ([how](Development#how-the-wiki-examples-were-made)).

## Pages

- [Getting started](Getting-Started): install with pipx or pip, or run from a clone; sign in to `gh`; the first run with a settings file; uninstalling.
- [Commands and options](Commands-And-Options): every flag and settings key, which one wins, which folder a run reads and writes, exit codes, and what goes to stdout and stderr.
- [Output files](Output-Files): every file and column the tool writes, the `run.log` line forms, line endings on each OS, and the CSV header migration.
- [Scheduling](Scheduling): the Windows task, cron, a systemd user timer and a launchd agent, and how often to run.
- [Data sources and limits](Data-Sources-And-Limits): what GitHub, npm, NuGet and pypistats.org return, how failures and retries are handled, and what no API offers.
- [FAQ](FAQ): short answers, each linking the page with the detail.
- [Development](Development): tests, the golden recording, the size budget, the release workflow, and how this wiki's examples were made.

## Elsewhere

- [README](https://github.com/m4bwav/repo-traffic#readme) and [CHANGELOG](https://github.com/m4bwav/repo-traffic/blob/master/CHANGELOG.md)
- [repo-traffic on PyPI](https://pypi.org/project/repo-traffic/)
- [Issues](https://github.com/m4bwav/repo-traffic/issues)

The current version is 1.0.0b1, a prerelease, uploaded to PyPI on 2026-10-09 (UTC). It is the only version on PyPI, so `pipx install repo-traffic` and `pip install repo-traffic` install it without `--pre` (checked 2026-10-08).
