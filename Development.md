How the project is built, tested and released. The rules contributors follow are in [AGENTS.md](https://github.com/m4bwav/repo-traffic/blob/master/AGENTS.md), and the decisions behind 1.0.0b1 are in the plan under `ai-docs/plans/`.

## Layout

| Path | What it is |
|---|---|
| `repo_traffic.py` | the whole tool, one module (594 lines at 1.0.0b1) |
| `pyproject.toml` | packaging (hatchling; the version is read from `__version__`), ruff, pytest and coverage settings |
| `install-task.ps1` | the Windows scheduled task ([Scheduling](Scheduling#windows-from-a-clone-install-taskps1)) |
| `repo_traffic.example.json` | the sample settings file |
| `tests/test_unit.py` | unit tests of every function, with `gh`, HTTP and sleep faked in process |
| `tests/test_golden.py` | the golden test |
| `tests/golden/` | the recording of 0.1.0 and the harness that made it |
| `scripts/check_size.py` | the size budget |
| `.github/workflows/` | `ci.yml` and `release.yml` |

The wheel holds only `repo_traffic.py`; the sdist adds the README, LICENSE, CHANGELOG and the sample settings file.

## Build and test

```sh
git clone https://github.com/m4bwav/repo-traffic.git
python -m pip install -r requirements-dev.txt
python -m pytest
```

The development tools are pinned exactly in `requirements-dev.txt`, with older pytest and coverage for Python 3.9. One run of the whole suite for this wiki, on Windows with Python 3.14.6, took 36.8 seconds:

<!-- outputs: skip (pytest run by hand for this wiki; its timing changes every run) -->
```text
80 passed, 1 skipped in 36.77s
```

The skipped test is the one that writes the exceptions files, which runs only when asked (below). No test reaches the real GitHub, npm, NuGet or pypistats.org. The other checks CI runs:

```sh
python -m coverage run -m pytest && python -m coverage report
python -m ruff check . && python -m ruff format --check .
python -m build && python -m twine check --strict dist/* && python scripts/check_size.py
```

Coverage must stay at 90 percent or more (branch coverage of `repo_traffic.py`).

## The golden test

Before the rewrite, the original script (0.1.0, commit 9b6e754) was run through 18 cases and every result recorded, on Windows and on Linux: `tests/golden/recording-windows.json` and `recording-posix.json`. The harness that made them runs a script with:

- a fake `gh` first on PATH, answering from the case;
- a local HTTP server answering for npm, NuGet and pypistats.org, with a header naming the host the script asked for;
- a fixed clock, and sleeps recorded instead of slept;
- a socket guard that refuses every address but 127.0.0.1.

`tests/test_golden.py` runs today's script through the same cases and compares every field (exit code, stdout, the last line of stderr, `gh` calls, requests, sleeps, every file) with the recording for its system. The only differences allowed are listed in `tests/golden/exceptions-windows.json` and `exceptions-posix.json`. Each is tagged with a change the maintainer ruled on, E1 to E7 in the plan: `--help` and usage errors, partial runs, no push access, where a failure is logged, the header migration, `repos.csv`, and ties sorted by name. The test also fails when a listed difference stops differing.

Nothing in `tests/golden/` changes except those two files, and they change only for a ruled change. To rewrite the file for your system, review it and keep the two in step:

```sh
REPO_TRAFFIC_WRITE_EXCEPTIONS=1 python -m pytest tests/test_golden.py
```

To check the recording still describes the original on your system:

```sh
python tests/golden/capture.py --check
```

To run the golden test against another copy of the script, such as an installed wheel's:

```sh
REPO_TRAFFIC_SCRIPT=/path/to/site-packages/repo_traffic.py python -m pytest tests/test_golden.py
```

Run that way against the 1.0.0b1 wheel installed from PyPI, for this wiki:

<!-- outputs: skip (pytest run by hand for this wiki; its timing changes every run) -->
```text
21 passed, 1 skipped in 35.16s
```

## Size budget

`scripts/check_size.py` grades three numbers, and CI fails on red:

| Measure | Green | Yellow (CI warns) | Red (CI fails) | 1.0.0b1 |
|---|---|---|---|---|
| lines of `repo_traffic.py` | up to 600 | up to 800 | over 800 | 594 |
| wheel size | up to 25 KB | up to 40 KB | over 40 KB | 13,087 bytes on PyPI |
| runtime dependencies | 0 | | any | 0 |

## CI

`ci.yml` runs on every push to master and every pull request:

- lint, format check, build, `twine check --strict` and the size budget, on Ubuntu with Python 3.14;
- `capture.py --check`, the unit tests and the golden test with coverage, on Ubuntu, Windows and macOS with Python 3.9 and 3.14, and on Ubuntu with 3.10 to 3.13;
- the built wheel installed in a fresh environment on each of the three systems, `repo-traffic --version` compared with `__version__`, and the golden test run against the installed module;
- a final job named `ci` that passes only when all of them passed. It is the required check on master.

## Releasing

1. In a pull request, bump `__version__` and add the CHANGELOG section. Merge after `ci` passes.
2. Wait for `ci` on master, then tag the merge commit and push the tag:

```sh
git tag v1.0.0 && git push origin v1.0.0
```

`release.yml` then:

- checks that the tag equals `v` plus `__version__`, that the commit is on master, that `ci` passed on it, and that the CHANGELOG has a section for the version (dated, for a final release);
- builds the wheel and sdist once, runs the tests, writes SHA256SUMS, and attests the files;
- **waits for the maintainer to approve the `pypi` environment** (Review deployments on the run);
- uploads to PyPI through Trusted Publishing (no token is stored; PyPI's publisher names `release.yml` and the environment `pypi`, so renaming either breaks publishing);
- creates the GitHub Release with the CHANGELOG section, the files and SHA256SUMS, marked as a prerelease for versions like `1.0.0b1`;
- on fresh Ubuntu, Windows and macOS runners, checks the release files against SHA256SUMS and their attestations, installs the version from PyPI and runs the golden test against it.

Nothing is published from a developer's machine. The 1.0.0b1 run passed every job, the three verify jobs included; the PyPI upload is dated 2026-10-09 03:24 UTC and the GitHub Release 03:25.

## How the wiki examples were made

Every command and output on this wiki comes from one Python program, saved in the repository as `ai-docs/notes/2026-10-08-wiki-verify.py`, with its output beside it (`2026-10-08-wiki-verify.out.txt`). It installs repo-traffic from PyPI into a fresh virtual environment and drives the installed module through the golden harness above, with invented accounts, repositories and packages, so nothing reached the real GitHub, npm, NuGet or pypistats.org. The commands that need no network (`--help`, `--version`, bad arguments) ran the real `repo-traffic` command with no `gh` on PATH.

The harness copies a script into a fresh folder and runs it, so the three ways of starting the tool were driven like this:

| Form | How the program ran it |
|---|---|
| `python repo_traffic.py` | the installed `repo_traffic.py` itself, copied into the case folder |
| `repo-traffic` | a small driver that imports the installed module and calls `repo_traffic.cli()`, which is what the console script does |
| `python -m repo_traffic` | a driver that runs the installed module with `runpy`, as `-m` does |

It ran on Windows (Python 3.14.6) and on Linux under WSL 2 (Python 3.14.4); the pages show the Linux run unless they say otherwise. The Windows run also registered both scheduled tasks under a test name, read them back and removed them, and installed and uninstalled with pipx. How to update this wiki for a new version is in the repository's `ai-docs/notes/2026-10-08-github-wiki.md`.
