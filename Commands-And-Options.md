repo-traffic has one command and no subcommands. Each run takes one snapshot: it reads GitHub and the registries you named, writes the data folder, prints the summary tables and exits.

## Usage

```console
$ repo-traffic --help
usage: repo-traffic [-h] [--owner OWNER] [--npm-user NPM_USER]
                    [--nuget-owner NUGET_OWNER]
                    [--pypi-packages PYPI_PACKAGES] [--data DATA] [--top TOP]
                    [--config CONFIG] [--version]

Save GitHub traffic and npm, NuGet and PyPI download counts before GitHub's 14
days run out.

options:
  -h, --help            show this help message and exit
  --owner OWNER         GitHub owner whose repos to read (default: the gh
                        login)
  --npm-user NPM_USER   npm username whose packages to count (default: npm
                        skipped)
  --nuget-owner NUGET_OWNER
                        nuget.org owner whose packages to count (default:
                        NuGet skipped)
  --pypi-packages PYPI_PACKAGES
                        comma-separated PyPI project names to count (default:
                        PyPI skipped)
  --data DATA           data folder, relative to the settings folder (default:
                        data)
  --top TOP             rows per summary table (default: 10)
  --config CONFIG       settings file (default: repo_traffic.json in the
                        settings folder)
  --version             show program's version number and exit
$ echo $?
0
```

`--help` and `--version` print to stdout, exit 0 and write nothing. The help text wraps to the terminal's width; the run above had no terminal, so Python assumed 80 columns.

```console
$ repo-traffic --version
repo-traffic 1.0.0b1
```

## Flags and settings keys

| Flag | Settings key | Value | Default |
|---|---|---|---|
| `--owner` | `owner` | the GitHub account whose repositories to read | the account `gh` is logged in as |
| `--npm-user` | `npm_user` | an npm username | none: npm skipped |
| `--nuget-owner` | `nuget_owner` | a nuget.org username | none: NuGet skipped |
| `--pypi-packages` | `pypi_packages` | flag: names joined by commas; key: a list, or one string with commas | none: PyPI skipped |
| `--data` | `data` | a folder; relative paths start at the settings folder, `~` is expanded | `data` |
| `--top` | `top` | a whole number: rows in each summary table | 10 |
| `--config` | | the settings file | `repo_traffic.json` in the settings folder |
| `--version`, `-h`/`--help` | | | |

The settings file is JSON, read as UTF-8. Keys it does not know are ignored without a word, so a misspelled key acts as if it were missing. This file names npm with a hyphen instead of an underscore:

```json
{
  "owner": "octo-example",
  "npm-user": "npm-example"
}
```

The run that read it made no npm request and wrote `ok 4 repos, 0 npm, 0 nuget` to `run.log`. `"top": 0` prints every table heading with no rows.

Flag rules (CHANGELOG 1.0.0b1): a repeated flag takes its last value, and abbreviations are refused (`--own` is not `--owner`).

## Which value wins

A flag beats the settings file, and the settings file beats the default. With this `repo_traffic.json`:

```json
{
  "owner": "octo-example",
  "npm_user": "npm-example",
  "nuget_owner": null,
  "top": 10
}
```

the flags add NuGet and cut each table to two rows:

```console
$ repo-traffic --top 2 --nuget-owner nuget-example
## npm downloads

| # | Package | Last 14 days | Last month |
|---|---|---|---|
| 1 | alpha-lib | 20 | 40 |
| 2 | gamma-cli | 20 | 41 |

## NuGet downloads

| # | Package | Last 6 weeks | All time |
|---|---|---|---|
| 1 | Example.Core | 251 | 251 |
| 2 | Example.Tools | 42 | 3,923 |
```

(The two traffic tables above the npm one are left out here.) `--top` cuts only what is printed and what goes into `summary.md`: the CSV files still got all three npm packages. `null` in the settings file counts as not set.

`--pypi-packages` keeps each name as you typed it in the tables and files, and asks pypistats.org for the normalised name (lower case, runs of `-`, `_` and `.` turned into one `-`):

```console
$ repo-traffic --owner octo-example --pypi-packages octo-tool,Octo_Helper
```

printed, after the traffic tables:

```text
## PyPI downloads

| # | Package | Last 14 days | Last month |
|---|---|---|---|
| 1 | octo-tool | 22 | 30 |
| 2 | Octo_Helper | 14 | 15 |
```

and requested `https://pypistats.org/api/packages/octo-helper/recent` for the second name.

## The settings folder

Every relative path starts at the settings folder: the default `repo_traffic.json`, and the data folder. Which folder that is depends on how the tool was started:

| Started as | Settings folder |
|---|---|
| `repo-traffic` (the installed command) | the current folder |
| `python repo_traffic.py` (a clone) | the folder that holds `repo_traffic.py` |
| `python -m repo_traffic` | the folder that holds the installed module, inside the Python environment (see below) |
| any of these with `--config FILE` | the folder that holds `FILE` |

So with `--config`, the run works the same from any folder, which is what a scheduler needs. With this `settings/repo_traffic.json`:

```json
{
  "owner": "octo-example",
  "data": "traffic"
}
```

a run from the folder above it:

```console
$ repo-traffic --config settings/repo_traffic.json
```

wrote its files next to the settings file:

```text
settings/
  repo_traffic.json
  traffic/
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

### Avoid `python -m repo_traffic` without `--config`

Run as a module, the tool takes the folder of the installed `repo_traffic.py` as its settings folder: `site-packages` in the environment it was installed into. It ignores `repo_traffic.json` in the current folder and writes `data/` into `site-packages`. A run in a folder whose `repo_traffic.json` named npm and NuGet accounts read only GitHub, for the `gh` login, and left this inside the environment:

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

Where the environment is not writable, the run would fail instead (not tested). With `--config` the module form behaves:

```console
$ python -m repo_traffic --config repo_traffic.json
```

read the settings in the current folder and wrote `data/` beside them.

## Exit codes

| Code | When | `run.log` |
|---|---|---|
| 0 | every source answered (one NuGet search replica down still counts) | `ok` |
| 1 | a source failed: the rest was saved, the summary lists what is missing | `partial` |
| 1 | the run stopped: settings file missing (with `--config`) or not JSON, `gh` not logged in | `FAILED` |
| 2 | bad arguments: nothing is read or written | nothing |

A repository without push access does not change the exit code: the run is `ok` and names it ([Data sources and limits](Data-Sources-And-Limits#github)).

A failed source:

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

## npm downloads

| # | Package | Last 14 days | Last month |
|---|---|---|---|
| 1 | gamma-cli | 20 | 41 |
| 2 | @octo-example/beta | 3 | 3 |

## NuGet downloads

| # | Package | Last 6 weeks | All time |
|---|---|---|---|
| 1 | Example.Core | 251 | 251 |
| 2 | Example.Tools | 42 | 3,923 |

## GitHub release asset downloads, all time

| # | Repo | Downloads |
|---|---|---|
| 1 | alpha-lib | 9 |

## Not counted this run

- npm alpha-lib (HTTP 429)

repo-traffic: some sources failed, see run.log: npm alpha-lib (HTTP 429)
$ echo $?
1
```

The npm stats API (a stand-in here) answered HTTP 429 to all five tries for `alpha-lib`; the other two packages were saved.

A settings file that is not valid JSON (a trailing comma after the last value) stops the run with a traceback on stderr, whose last line on Python 3.14 is:

```console
$ repo-traffic
json.decoder.JSONDecodeError: Illegal trailing comma before end of object: line 2 column 26 (char 27)
$ echo $?
1
```

and one line in `data/run.log`:

```text
2026-10-08T09:00:00 FAILED JSONDecodeError('Illegal trailing comma before end of object: line 2 column 26 (char 27)')
```

Older Pythons word the JSON error differently. A `--config` file that does not exist stops the same way; the log goes to `data/` in the folder the missing file would be in, which is created for it:

```console
$ repo-traffic --config settings/missing.json
FileNotFoundError: [Errno 2] No such file or directory: 'settings/missing.json'
$ echo $?
1
```

```text
2026-10-08T09:00:00 FAILED FileNotFoundError(2, 'No such file or directory')
```

That is the Linux run; on Windows the path prints as `'settings\\missing.json'`. Bad arguments exit 2, print the usage to stderr and write nothing:

```console
$ repo-traffic --top
usage: repo-traffic [-h] [--owner OWNER] [--npm-user NPM_USER]
                    [--nuget-owner NUGET_OWNER]
                    [--pypi-packages PYPI_PACKAGES] [--data DATA] [--top TOP]
                    [--config CONFIG] [--version]
repo-traffic: error: argument --top: expected one argument
$ echo $?
2
```

The last line for the other cases:

| Command | Last line on stderr |
|---|---|
| `repo-traffic --own octo-example` | `repo-traffic: error: unrecognized arguments: --own octo-example` |
| `repo-traffic --owners octo-example` | `repo-traffic: error: unrecognized arguments: --owners octo-example` |
| `repo-traffic --top many` | `repo-traffic: error: argument --top: invalid int value: 'many'` |

## stdout and stderr

| Stream | What goes there |
|---|---|
| stdout | the gap warning (when there is one), then the summary tables, the "No traffic access" section and the "Not counted this run" list; `--help`; `--version` |
| stderr | `repo-traffic: some sources failed, see run.log: ...` on exit 1 with a partial run; Python's traceback when the run stops; usage errors |

The summary on stdout is `summary.md` without its first line (`# Repo traffic for OWNER, DATE`) and without the gap quote, which stdout prints as a plain line instead. The Windows task from `install-task.ps1` runs under `pythonw`, which has no console, so there the files are the only record.
