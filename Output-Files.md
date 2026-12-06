Each run writes into the data folder (`data` in the settings folder unless `--data` or the `data` key says otherwise; see [Commands and options](Commands-And-Options#the-settings-folder)). A run with every source named left this:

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

| File | Written how | One row or entry per |
|---|---|---|
| `daily.csv` | read, merged and rewritten whole | repository and day with traffic |
| `downloads.csv` | appended | package per run, plus repositories with release downloads |
| `repos.csv` | appended | repository per run |
| `run.log` | appended | run (two lines when a gap warning comes first) |
| `snapshots/DATE/github.json` | written fresh | repository |
| `snapshots/DATE/packages.json` | written fresh | package |
| `snapshots/DATE/summary.md` | written fresh | run |

`DATE` is the local date of the run. The tool writes nothing outside the data folder (README, "What it does not do"). Every file is UTF-8 without a byte order mark. The examples below come from one run of the invented account `octo-example` on 2026-10-08 with npm, NuGet and PyPI named (the settings file in [Getting started](Getting-Started#the-first-run-with-a-settings-file)).

## Line endings

| File | Windows | Linux |
|---|---|---|
| the three CSV files | CRLF | CRLF |
| `run.log`, `github.json`, `packages.json`, `summary.md` | CRLF | LF |
| the tables on stdout | CRLF | LF |

Python's `csv` module ends rows with CRLF on every system; the other files are written in text mode, which uses the system's line ending. Both columns were measured on 2026-10-08. macOS was not tested.

## daily.csv

| Column | Holds |
|---|---|
| `repo` | repository name, without the owner |
| `date` | the day, `YYYY-MM-DD`, as GitHub dates it (UTC midnight) |
| `views` | page views that day |
| `views_uniques` | unique visitors that day |
| `clones` | clones that day |
| `clones_uniques` | unique cloners that day |

```text
repo,date,views,views_uniques,clones,clones_uniques
alpha-lib,2026-09-25,10,4,0,0
alpha-lib,2026-09-26,6,3,3,2
alpha-lib,2026-09-27,0,0,5,5
alpha-lib,2026-09-28,8,5,0,0
beta-tool,2026-10-01,5,5,0,0
beta-tool,2026-10-02,0,0,2,1
gamma-private,2026-10-06,7,5,0,0
gamma-private,2026-10-07,1,1,2,1
```

A day with views and no clones gets `0` clones, and the other way round. A repository with no traffic in the 14 days (`delta-empty` here) gets no rows. Each run reads the file and puts in every day GitHub returned; a day already there takes the new numbers. Days GitHub no longer returns stay. Then it sorts by repository and date and writes the whole file again. A second run 13 days later turned the file above into this:

```text
repo,date,views,views_uniques,clones,clones_uniques
alpha-lib,2026-09-25,10,4,0,0
alpha-lib,2026-09-26,6,3,3,2
alpha-lib,2026-09-27,0,0,5,5
alpha-lib,2026-09-28,8,5,0,0
alpha-lib,2026-10-15,0,0,1,1
beta-tool,2026-10-01,5,5,0,0
beta-tool,2026-10-02,0,0,2,1
gamma-private,2026-10-06,7,5,0,0
gamma-private,2026-10-07,4,3,2,1
gamma-private,2026-10-08,2,2,0,0
gamma-private,2026-10-09,0,0,0,0
gamma-private,2026-10-10,9,6,0,0
```

`gamma-private` on 2026-10-07 went from 1 view to 4: the first run saw that day before it was over, and the second run's count replaced it. A `daily.csv` saved by Excel as "CSV UTF-8" starts with a byte order mark; the tool reads it and writes the file back without one.

## downloads.csv

| Column | npm | NuGet | PyPI | GitHub releases |
|---|---|---|---|---|
| `snapshot` | run date | run date | run date | run date |
| `registry` | `npm` | `nuget` | `pypi` | `github-release` |
| `package` | package name | package ID | the name as you gave it | repository name |
| `last_14_days` | sum of the 14 daily counts | empty | sum of the 14 daily counts | empty |
| `last_month` | npm's last-month figure | empty | pypistats.org's last-month figure | empty |
| `last_6_weeks` | empty | the 6-week stats report total, or empty when there is none | empty | empty |
| `total` | empty | all-time downloads | empty | all asset downloads of every release read |

```text
snapshot,registry,package,last_14_days,last_month,last_6_weeks,total
2026-10-08,npm,alpha-lib,20,40,,
2026-10-08,npm,@octo-example/beta,3,3,,
2026-10-08,npm,gamma-cli,20,41,,
2026-10-08,nuget,Example.Core,,,251,251
2026-10-08,nuget,Example.Tools,,,42,3923
2026-10-08,pypi,octo-tool,22,30,,
2026-10-08,github-release,alpha-lib,,,,9
```

The 14 days end yesterday: a run on 2026-10-08 counts 2026-09-24 to 2026-10-07. A `github-release` row appears only for a repository whose release assets have more than 0 downloads. NuGet's `total` is the highest of three numbers: each search replica's all-time count and the 6-week report's total, so `Example.Core` shows 251 although both replicas said less ([why](Data-Sources-And-Limits#nuget)). A package that failed this run gets no row; the run is `partial`.

## repos.csv

| Column | Holds |
|---|---|
| `snapshot` | run date |
| `repo` | repository name |
| `private` | `true` or `false` |
| `fork` | `true` or `false` |
| `stars` | stargazers at the time of the run |
| `forks` | forks at the time of the run |
| `release_downloads` | all asset downloads of the releases read (the first 100 GitHub lists) |

```text
snapshot,repo,private,fork,stars,forks,release_downloads
2026-10-08,alpha-lib,false,false,12,3,9
2026-10-08,beta-tool,false,true,0,0,0
2026-10-08,gamma-private,true,false,0,0,0
2026-10-08,delta-empty,false,false,1,0,0
```

`repos.csv` is new in 1.0.0b1, so an existing data folder gets it at the first run of this version.

## run.log

One line per run, starting with the local time to the second. The forms:

| Form | Meaning |
|---|---|
| `TIME ok COUNTS` | every source answered |
| `TIME ok COUNTS; no traffic access: REPOS` | GitHub refused traffic for those repositories; still `ok`, exit 0 |
| `TIME ok COUNTS; nuget replica down: HOST (REASON)` | one NuGet search replica failed and the other answered |
| `TIME partial COUNTS; failed: SOURCE (REASON); ...` | those sources are missing from this run; exit 1 |
| `TIME FAILED EXCEPTION` | the run stopped (Python's name for the error and its message); exit 1 |
| `TIME gap: N days since the last run that saved GitHub traffic (DATE); traffic from before DATE was not saved` | written just before the run's own line |

`COUNTS` is `N repos, N npm, N nuget`, with `, N pypi` added when PyPI projects are named. A `nuget stats report ID (REASON)` note can follow too, when a stats report fails with anything but HTTP 404. Lines from the runs on this wiki:

```text
2026-10-08T09:00:00 ok 4 repos, 3 npm, 2 nuget, 1 pypi
```

```text
2026-10-08T09:00:00 ok 4 repos, 0 npm, 0 nuget; no traffic access: gamma-private
```

```text
2026-10-08T09:00:00 ok 4 repos, 0 npm, 2 nuget; nuget replica down: azuresearch-usnc (HTTP 503)
```

```text
2026-10-08T09:00:00 partial 4 repos, 2 npm, 0 nuget; failed: npm @octo-example/beta (bad response: Expecting value: line 1 column 1 (char 0))
```

```text
2026-10-08T09:00:00 FAILED JSONDecodeError('Illegal trailing comma before end of object: line 2 column 26 (char 27)')
```

```text
2026-11-01T09:00:00 gap: 17 days since the last run that saved GitHub traffic (2026-10-15); traffic from before 2026-10-18 was not saved
2026-11-01T09:00:00 ok 4 repos, 0 npm, 0 nuget
```

The gap line counts back to the last `ok` line, or the last `partial` line whose failure was not the GitHub repository list. With an `ok` on 2026-10-15, a `partial` for npm on 2026-10-22 and a `partial` for `github repo list` on 2026-10-29, a run on 2026-11-01 wrote no gap line: 2026-10-22 counted. The gap line also goes to stdout and, as a quote, to the top of `summary.md`.

## snapshots/DATE/github.json

Everything the GitHub API returned, by repository, indented one space. Keys per repository:

| Key | Holds |
|---|---|
| `private`, `fork`, `stars`, `forks` | from `gh repo list` |
| `views` | GitHub's views answer: `count`, `uniques` and a `views` list of days with `timestamp`, `count`, `uniques` |
| `clones` | the same for clones, with a `clones` list |
| `referrers` | the top referring sites: `referrer`, `count`, `uniques` |
| `paths` | the most viewed pages: `path`, `title`, `count`, `uniques` |
| `release_downloads` | per release tag, per asset name, its download count |
| `traffic_error` | only when GitHub refused a traffic call: the first line `gh` printed |

A repository the account cannot push to:

```text
 "gamma-private": {
  "private": true,
  "fork": false,
  "stars": 0,
  "forks": 0,
  "views": null,
  "clones": null,
  "referrers": null,
  "paths": null,
  "release_downloads": {},
  "traffic_error": "gh: Must have push access to repository (HTTP 403)"
 },
```

The error text there is the test stand-in's, written to look like `gh`'s.

## snapshots/DATE/packages.json

`npm` and `nuget` are always there (empty when not named); `pypi` only when projects are named. Per package:

| Section | Keys |
|---|---|
| `npm` | `daily` (14 days of `downloads` and `day`), `last_month` |
| `nuget` | `total`, `versions` (all time, per version, from the replica with the higher total), `last_6_weeks` (or `null`), `last_6_weeks_versions`, `last_6_weeks_clients` |
| `pypi` | `daily` (the days in the 14-day window, without mirrors), `last_day`, `last_week`, `last_month` |

The NuGet part of the example run:

```text
 "nuget": {
  "Example.Core": {
   "total": 251,
   "versions": {
    "1.0.0": 183
   },
   "last_6_weeks": 251,
   "last_6_weeks_versions": {
    "1.0.0": 199,
    "1.0.0-beta.1": 52
   },
   "last_6_weeks_clients": {
    "NuGet Client": 150,
    "(unknown)": 49,
    "Go-http-client": 52
   }
  },
```

`total` can be larger than the sum of `versions`, as here, because it may come from the stats report.

## snapshots/DATE/summary.md

The tables printed on stdout, under a heading:

```text
# Repo traffic for octo-example, 2026-10-08

## Unique cloners, last 14 days

| # | Repo | Unique cloners | Clones |
|---|---|---|---|
| 1 | alpha-lib | 5 | 8 |
| 2 | beta-tool | 1 | 2 |
| 3 | gamma-private | 1 | 2 |
| 4 | delta-empty | 0 | 0 |
```

The tables, each left out when it would be empty: unique cloners, unique visitors, npm, NuGet, PyPI, release downloads. Each is sorted by its first number, then the second, then the name, and cut to `top` rows; numbers have thousands separators (`3,923`). After the tables come "No traffic access" and "Not counted this run" when they apply. The npm and PyPI tables tie-break on the name, not on the last-month column: `alpha-lib` (20, 40) comes before `gamma-cli` (20, 41).

## Two runs on one day

The second run writes over that day's snapshot folder and appends a second block of rows to `downloads.csv` and `repos.csv`, with the same date:

```text
snapshot,repo,private,fork,stars,forks,release_downloads
2026-10-08,alpha-lib,false,false,12,3,9
2026-10-08,beta-tool,false,true,0,0,0
2026-10-08,gamma-private,true,false,0,0,0
2026-10-08,delta-empty,false,false,1,0,0
2026-10-08,alpha-lib,false,false,12,3,9
2026-10-08,beta-tool,false,true,0,0,0
2026-10-08,gamma-private,true,false,0,0,0
2026-10-08,delta-empty,false,false,1,0,0
```

`daily.csv` does not grow, since its rows are keyed by repository and day. Drop duplicate `snapshot` blocks when you analyse the appended files.

## The downloads.csv header migration

The first test runs of 0.1.0 wrote `downloads.csv` with six columns (no `last_6_weeks`). The first 1.0.0b1 run that finds that header rewrites the file once with the current header, maps each six-column row by name, keeps seven-column rows as they are, and saves the old file as `downloads.csv.bak`:

```text
snapshot,registry,package,last_14_days,last_month,total
2026-10-01,npm,alpha-lib,9,30,
```

became, with that run's rows appended:

```text
snapshot,registry,package,last_14_days,last_month,last_6_weeks,total
2026-10-01,npm,alpha-lib,9,30,,
2026-10-08,npm,alpha-lib,20,40,,
2026-10-08,npm,@octo-example/beta,3,3,,
2026-10-08,npm,gamma-cli,20,41,,
2026-10-08,nuget,Example.Core,,,251,251
2026-10-08,nuget,Example.Tools,,,42,3923
2026-10-08,github-release,alpha-lib,,,,9
```

with `downloads.csv.bak` holding the two original lines. A row of any other width stops the migration and leaves the file untouched; the run is `partial`:

```text
2026-10-08T09:00:00 partial 4 repos, 3 npm, 2 nuget; failed: downloads.csv line 3 has 3 columns; not migrating it
```

A header the tool does not know is left alone too, and no rows are added to that file; the other files are written as usual:

```text
2026-10-08T09:00:00 partial 4 repos, 0 npm, 0 nuget; failed: downloads.csv has an unknown header, so no rows were added: date,package,count
```

The project's rule is that columns are only ever added at the end, with the old header added to the migration list (AGENTS.md).
