repo-traffic reads four sources: GitHub through `gh`, and the npm, NuGet and pypistats.org web APIs directly. It sends nothing else anywhere and has no telemetry (README). Every web request carries the User-Agent `repo-traffic` and waits at most 30 seconds for an answer. The requests and retries on this page were recorded by the test harness, with stand-ins answering in place of the real services.

Every source fails the same way. The source (or the one package) is left out of this run and everything else is saved. `run.log` says `partial` and names it, the summary lists it under "Not counted this run", and the exit status is 1 ([Commands and options](Commands-And-Options#exit-codes)).

## GitHub

Through `gh`, logged in as you:

| Call | What it gives | Limit |
|---|---|---|
| `gh repo list OWNER --limit 1000 --json name,isPrivate,isFork,stargazerCount,forkCount` | the repositories, with private, fork, stars and forks | 1000 repositories |
| `gh api repos/OWNER/REPO/releases?per_page=100` | release asset download counts | the first 100 releases |
| `gh api repos/OWNER/REPO/traffic/views?per=day` | views per day, with uniques | 14 days |
| `gh api repos/OWNER/REPO/traffic/clones?per=day` | clones per day, with uniques | 14 days |
| `gh api repos/OWNER/REPO/traffic/popular/referrers` | referring sites | top 10 over 14 days |
| `gh api repos/OWNER/REPO/traffic/popular/paths` | most viewed pages | top 10 over 14 days |

Forks and private repositories are included; `repos.csv` marks them. What GitHub's documentation says about traffic (read 2026-10-08):

- Only people with push (write) access to a repository can see its traffic.
- Every endpoint covers the last 14 days; timestamps are UTC midnight.
- "Full clones and visitor information update hourly, while referring sites and popular content sections update daily."

GitHub does not say who viewed or cloned, and does not separate bots from people; your own CI's clones count (README). When GitHub refuses traffic for a repository, the run carries on and stays `ok` with exit status 0. It names the repository in `run.log`, in `github.json` as `traffic_error`, and at the end of the summary:

```console
$ repo-traffic
## GitHub release asset downloads, all time

| # | Repo | Downloads |
|---|---|---|
| 1 | alpha-lib | 9 |

## No traffic access

GitHub refused traffic for this repo (it needs push access): gamma-private
$ echo $?
0
```

(The two traffic tables above it are left out here; `gamma-private` sat in them at 0.) When the repository list itself fails, the whole GitHub part is missing:

```text
2026-10-08T09:00:00 partial 0 repos, 0 npm, 0 nuget; failed: github repo list (gh exited 1)
```

A traffic call that fails for another reason is handled the same way as a refused one: the first line of `gh`'s error goes into `traffic_error`.

## npm

| Request | What it gives |
|---|---|
| `https://registry.npmjs.org/-/v1/search?size=250&text=maintainer:USER` | the packages USER maintains (at most 250) |
| `https://api.npmjs.org/downloads/range/START:END/PACKAGE` | daily downloads for the 14 days ending yesterday |
| `https://api.npmjs.org/downloads/point/last-month/PACKAGE` | the last-month total |

The npm stats API limits bursts. repo-traffic waits one second after each package, and tries each request up to five times:

- HTTP 429: it waits for the `Retry-After` header's seconds (kept between 0 and 120), or 10, 20, 30, then 40 seconds when there is none.
- An empty or cut-off answer (npm sends an empty body to bursts): it waits 10, 20, 30, then 40 seconds.
- A dropped connection or a timeout: it waits 5 seconds.

Two 429 answers for one package, then a good one, were recorded as waits of `10, 20, 1, 1, 1` seconds and a normal `ok` run. An answer that stayed empty all five times cost 100 seconds and left that package out:

```text
- npm @octo-example/beta (bad response: Expecting value: line 1 column 1 (char 0))
```

A search answer of HTTP 404 fails all of npm: `npm search (HTTP 404)`.

## NuGet

| Request | What it gives |
|---|---|
| `https://azuresearch-usnc.nuget.org/query?take=1000&prerelease=true&semVerLevel=2.0.0&q=owner:OWNER` | all-time downloads, in total and per version |
| `https://azuresearch-ussc.nuget.org/query?...` (the same query) | the same, from the second replica |
| `https://www.nuget.org/stats/reports/packages/ID?groupby=Version` | the last 6 weeks, per version and per client |

NuGet's search runs on these two replicas, and they lag behind nuget.org and disagree: on 2026-10-08 one said 0 for a package nuget.org showed 251 for (README). repo-traffic asks both and keeps, per package, the answer with the higher total. The stats report is the JSON behind the "Full stats" link on a package's page. It is undocumented and could change.

- `total` is the highest of the two replicas' totals and the report's 6-week total. In the example run the replicas said 0 and 183 for `Example.Core`, the report said 251, and 251 was saved.
- `versions` (all time, per version) comes from the replica with the higher total, so it can add up to less than `total`.
- One replica down (unreachable, or an HTTP error such as 503) is a note on an `ok` line, not a failure: `nuget replica down: azuresearch-usnc (HTTP 503)`.
- Both down fails NuGet for the run. An unreachable host is retried five times, 5 seconds apart, so two dead replicas cost 40 seconds.
- A replica answering in a shape the tool does not know fails NuGet at once, even if the other replica is fine.
- A stats report that answers 404 leaves `last_6_weeks` empty (`null` in `packages.json`, 0 in the summary) and adds no note. Any other report error adds a note: `nuget stats report ID (REASON)`.

A run with no report for `Example.Core`:

```text
## NuGet downloads

| # | Package | Last 6 weeks | All time |
|---|---|---|---|
| 1 | Example.Core | 0 | 7 |
```

## PyPI (pypistats.org)

PyPI has no API that lists a user's projects, so you name them (`--pypi-packages` or `pypi_packages`). The counts come from [pypistats.org](https://pypistats.org/api/), not from PyPI itself:

| Request | What it gives |
|---|---|
| `https://pypistats.org/api/packages/NAME/recent` | `last_day`, `last_week`, `last_month` |
| `https://pypistats.org/api/packages/NAME/overall?mirrors=false` | daily downloads; the tool keeps the `without_mirrors` rows of the 14 days ending yesterday |

`NAME` is the project name normalised: lower case, with each run of `-`, `_` and `.` turned into one `-` (`Octo_Helper` is asked for as `octo-helper`). The name you gave stays in the files. From the pypistats.org API page (read 2026-10-08): data is updated once a day, time series are kept for 180 days, and rate limits apply per IP address without published numbers. The daily figures are without mirrors; the page does not say whether `/recent`, where `last_month` comes from, counts mirrors.

A name pypistats.org does not know fails that project only:

```text
- pypi not-on-pypi (HTTP 404: not on pypistats.org)
```

## What is not counted

- GitHub Pages traffic: no API offers it (README).
- Dependents, the "Used by" count: GitHub shows it only as a web page, and libraries.io needs an API key (the modernization plan, decision D10).
- Who viewed or cloned, and whether it was a person or a bot: GitHub does not say.
- More than 14 days back: GitHub does not keep it, which is why the tool exists.
