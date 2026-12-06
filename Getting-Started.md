New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python).
2. The GitHub CLI, signed in. Skip if `gh auth status` says you are logged in; otherwise see [Install the GitHub CLI](Install-GitHub-CLI).
3. repo-traffic itself, as in [Install with pipx](#install-with-pipx) below.

Stuck? See [Troubleshooting](Troubleshooting).

repo-traffic needs Python 3.9 or later and the GitHub CLI (`gh`), logged in as an account with push access to the repositories you want traffic for. GitHub shows traffic only to accounts that can push. Nothing else is installed: the package has no runtime dependencies.

Where it was run for this wiki: Windows 11 with Python 3.14.6, and Linux (Ubuntu under WSL 2) with Python 3.14.4. The project's CI tests Python 3.9 and 3.14 on Ubuntu, Windows and macOS, and 3.10 to 3.13 on Ubuntu. macOS was not tested for this wiki.

## Install with pipx

[pipx](https://pipx.pypa.io/) puts the tool in its own environment and the `repo-traffic` command on your PATH:

```console
$ pipx install repo-traffic
  installed package repo-traffic 1.0.0b1, installed using Python 3.14.6
  These apps are now available
    - repo-traffic.exe
```

That run was on Windows with pipx 1.17.12; on Linux and macOS the command is named `repo-traffic`. If pipx says its folder is not on your PATH, `pipx ensurepath` adds it (not run here, since it changes the user's PATH).

## Install with pip

```sh
python -m pip install --user repo-traffic
```

The `--user` form was not tested here; the same package installed with pip into a fresh virtual environment, on both systems. Check the install:

```console
$ repo-traffic --version
repo-traffic 1.0.0b1
```

Until 1.0.0 is out, 1.0.0b1 is the only version on PyPI, and both pip and pipx install it without `--pre` (checked 2026-10-08). The wheel holds one module, `repo_traffic.py`, byte for byte the file at the tag `v1.0.0b1`.

## Run it from a clone

```sh
git clone https://github.com/m4bwav/repo-traffic.git
```

Then run the file with Python, nothing installed. Run this way, it reads `repo_traffic.json` from the folder that holds `repo_traffic.py` and writes `data/` there, whatever folder you start it from:

```console
$ python repo_traffic.py
```

With the settings file from the next section beside the script, that run wrote this `run.log` line, as the installed command does:

```text
2026-10-08T09:00:00 ok 4 repos, 3 npm, 2 nuget, 1 pypi
```

The Windows task that `install-task.ps1` registers runs the clone this way ([Scheduling](Scheduling#windows-from-a-clone-install-taskps1)).

## Sign in to gh

```sh
gh auth login
```

```sh
gh auth status
```

Neither was run for this wiki (both reach the real GitHub). With no `--owner` and no `owner` in the settings file, repo-traffic asks `gh` for the logged-in account's name. When `gh` cannot answer (not logged in, for example), the run stops before writing anything but the log:

```console
$ repo-traffic
subprocess.CalledProcessError: Command '['gh', 'api', 'user', '-q', '.login']' returned non-zero exit status 1.
$ echo $?
1
```

That is the last line of a Python traceback on stderr. `data/run.log` gets one line:

```text
2026-10-08T09:00:00 FAILED CalledProcessError(1, ['gh', 'api', 'user', '-q', '.login'])
```

The `gh` in that run was the test harness's stand-in, answering as `gh` does when no one is logged in (exit status 1). repo-traffic does not print what `gh` said.

## The first run with a settings file

A settings file saves typing the flags. Copy [repo_traffic.example.json](https://github.com/m4bwav/repo-traffic/blob/master/repo_traffic.example.json) to `repo_traffic.json` in the folder you run from and fill it in:

```json
{
  "owner": "octo-example",
  "npm_user": "npm-example",
  "nuget_owner": "nuget-example",
  "pypi_packages": ["octo-tool"],
  "data": "data",
  "top": 10
}
```

Every key is optional; leave out a registry and it is skipped. The keys and their flags are in [Commands and options](Commands-And-Options#flags-and-settings-keys). With that file, a run prints a table per source:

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
| 1 | alpha-lib | 20 | 40 |
| 2 | gamma-cli | 20 | 41 |
| 3 | @octo-example/beta | 3 | 3 |

## NuGet downloads

| # | Package | Last 6 weeks | All time |
|---|---|---|---|
| 1 | Example.Core | 251 | 251 |
| 2 | Example.Tools | 42 | 3,923 |

## PyPI downloads

| # | Package | Last 14 days | Last month |
|---|---|---|---|
| 1 | octo-tool | 22 | 30 |

## GitHub release asset downloads, all time

| # | Repo | Downloads |
|---|---|---|
| 1 | alpha-lib | 9 |
$ echo $?
0
```

The run paused one second after each npm, NuGet and PyPI package (six pauses here), so a run with many packages takes a while. What each file holds is in [Output files](Output-Files). The data folder can hold traffic for private repositories (`gamma-private` above), so keep it out of public repositories.

## Uninstall

```console
$ pipx uninstall repo-traffic
```

Uninstalling leaves the data folder and the settings file alone; delete them yourself if you want them gone. A scheduled task, timer or agent stays registered until you remove it ([Scheduling](Scheduling)).
