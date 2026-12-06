The repository had no issues or discussions when this was written, so these questions come from the README, the code and the test runs behind this wiki.

## How often do I have to run it?

At least every 14 days; weekly or every 13 days leaves a margin. GitHub keeps 14 days of traffic, and a run more than 14 days after the last one that saved GitHub traffic writes a gap line saying what was lost. The README's cron line (the 1st and 15th) leaves more than 14 days 11 times a year. See [Scheduling](Scheduling#how-often-avoid-the-1st-and-the-15th).

## I missed a run. Can I get the traffic back?

No. GitHub serves only the last 14 days, so days older than that at the next run are gone. The run's gap line, in `run.log`, on stdout and at the top of `summary.md`, gives the date from which traffic was not saved ([Output files](Output-Files#runlog)).

## Why is a repository missing from daily.csv?

`daily.csv` gets rows only for days with traffic. A repository nobody viewed or cloned in the 14 days has no rows, though it is still in `repos.csv` and the summary at 0. A repository you cannot push to has no traffic either: the run names it under "No traffic access" ([Data sources and limits](Data-Sources-And-Limits#github)).

## The exit status was 1, but files were written. Is the data broken?

No. Exit status 1 with a `partial` line in `run.log` means one source failed (npm rate limits, for example) and everything else was saved and merged. The line and the summary's "Not counted this run" list name what is missing. Exit status 1 with a `FAILED` line means the run stopped. See [Commands and options](Commands-And-Options#exit-codes).

## Why does the NuGet all-time count differ from nuget.org?

NuGet's two search replicas lag behind nuget.org and disagree with each other. repo-traffic keeps the highest of the two replicas' totals and the 6-week stats report's total, which is closer but can still trail the site ([Data sources and limits](Data-Sources-And-Limits#nuget)).

## Can I run it twice on the same day?

Yes, but `downloads.csv` and `repos.csv` get a second block of rows with the same date, and that day's snapshot folder is written over. `daily.csv` is not duplicated ([Output files](Output-Files#two-runs-on-one-day)).

## Where did my data go after `python -m repo_traffic`?

Into the Python environment's `site-packages` folder, next to the installed module, and the settings file in the current folder was ignored. Use the `repo-traffic` command, or add `--config` ([Commands and options](Commands-And-Options#avoid-python--m-repo_traffic-without---config)).

## I put a key in repo_traffic.json and nothing changed.

Check its spelling: unknown keys are ignored without a message. The keys use underscores (`npm_user`, `nuget_owner`, `pypi_packages`); the flags use hyphens. The table is in [Commands and options](Commands-And-Options#flags-and-settings-keys).

## Does it count my own clones?

Yes. GitHub does not separate your clones, bots or CI from anyone else's (README).

## Is the data folder safe to publish?

Not as it stands: it holds traffic for private repositories too (`private` is `true` in `repos.csv`). Keep it private, or point `--data` at a private repository or a notes folder ([Output files](Output-Files)).

## Can I open the CSV files in Excel?

Yes. They are UTF-8 with CRLF line endings and no byte order mark. If you save `daily.csv` from Excel as "CSV UTF-8", Excel adds a byte order mark; the next run reads the file and writes it back without one ([Output files](Output-Files#dailycsv)).

## Why do I have to list my PyPI projects?

PyPI has no API that lists a user's projects. Name them with `--pypi-packages` or `pypi_packages`; the counts come from pypistats.org ([Data sources and limits](Data-Sources-And-Limits#pypi-pypistatsorg)).

## Does pip install the beta?

Yes, for now: 1.0.0b1 is the only version on PyPI, and pip and pipx install it without `--pre` (checked 2026-10-08). Once 1.0.0 is out, a plain install gets 1.0.0 ([Getting started](Getting-Started#install-with-pip)).
