GitHub keeps 14 days of traffic, so a run must come at least every 14 days or days are lost. When the last run that saved GitHub traffic is more than 14 days old, the run says so in a gap line ([Output files](Output-Files#runlog)). Run it weekly, or every 13 days as the Windows task does; both leave a margin for a machine that was off.

| Way | Interval | Catches up after the machine was off | Tested here |
|---|---|---|---|
| Windows task from a clone (`install-task.ps1`) | 13 days | yes (`StartWhenAvailable`) | registered, read back and removed; never fired |
| Windows task for the pipx command | 13 days | yes (`StartWhenAvailable`) | registered, read back and removed; never fired |
| cron | weekly | no | not tested |
| systemd user timer | weekly | yes (`Persistent=true`) | unit files checked with `systemd-analyze verify`; not enabled |
| launchd agent | weekly | after sleep; Apple's man page says nothing about a machine that was off | the plist parsed; not tested on a Mac |

"Never fired" means the scheduler never started repo-traffic: a real run would have read the real GitHub. The test tasks were registered under a test name, so that no task called `repo-traffic` was touched.

## How often: avoid the 1st and the 15th

The README's cron line runs on the 1st and 15th of each month:

<!-- outputs: skip (the README's line, quoted; this wiki recommends the weekly line below) -->
```text
0 9 1,15 * * cd /path/to/your/data-folder && "$HOME/.local/bin/repo-traffic"
```

From the 15th to the 1st is 16 or 17 days in every month but February. Counted over the 26 runs from October 2026 to October 2027:

```text
runs: 26, gaps over 14 days (repo-traffic writes a gap line): 11
```

Each of those runs writes a gap line, because GitHub has dropped one or two days since the run before. A weekly schedule never leaves more than 7 days.

## Windows from a clone (install-task.ps1)

From the clone's folder, in PowerShell 7:

```powershell
pwsh -File install-task.ps1
```

The parameters and their defaults:

```sh
pwsh -File install-task.ps1 -Days 13 -At 09:00 -Name repo-traffic
```

It registers a task for the current user that runs the clone's `repo_traffic.py` with `pythonw.exe` (no console window), found next to the first `python` on PATH, every 13 days at 09:00. The task registered under a test name read back as:

```text
Execute: <python folder>\pythonw.exe
Arguments: "<clone>\repo_traffic.py"
WorkingDirectory: <clone>
Trigger: MSFT_TaskDailyTrigger, DaysInterval 13, at 09:00:00
StartWhenAvailable: True
DisallowStartIfOnBatteries: False
StopIfGoingOnBatteries: False
ExecutionTimeLimit: PT72H
LogonType: Interactive
```

`<python folder>` and `<clone>` stand for the real paths. What that means:

- The settings folder is the clone, so `repo_traffic.json` and `data/` sit next to the script ([the settings folder](Commands-And-Options#the-settings-folder)).
- `StartWhenAvailable` starts a missed run as soon as the PC is on again. The task runs on battery too.
- `LogonType: Interactive`: it runs as you, and only while you are logged on.
- Running `install-task.ps1` again with the same `-Name` replaces the task (`-Force`).
- It takes the `python` on PATH when you register it. A different Python later on means registering again.
- `pythonw` has no console, so nothing is printed anywhere. Check `data/run.log` after the first run.

The task runs the clone's file, not the pipx command, so `git pull` in the clone is how it gets a new version.

## Windows for the pipx command

`install-task.ps1` knows only the clone. For the installed `repo-traffic` command, with the settings and data in a folder of your own:

```powershell
$exe = (Get-Command repo-traffic).Source
$folder = "$HOME\repo-traffic-data"
$action = New-ScheduledTaskAction -Execute $exe -WorkingDirectory $folder `
    -Argument "--config `"$folder\repo_traffic.json`""
$trigger = New-ScheduledTaskTrigger -Daily -DaysInterval 13 -At 09:00
$settings = New-ScheduledTaskSettingsSet -StartWhenAvailable -AllowStartIfOnBatteries -DontStopIfGoingOnBatteries
Register-ScheduledTask -TaskName repo-traffic -Action $action -Trigger $trigger -Settings $settings
```

Put `repo_traffic.json` in that folder first. Registered under a test name, it read back as:

```text
Execute: <scripts>\repo-traffic.exe
Arguments: --config "<home>\repo-traffic-data\repo_traffic.json"
WorkingDirectory: <home>\repo-traffic-data
Trigger: MSFT_TaskDailyTrigger, DaysInterval 13, at 09:00:00
StartWhenAvailable: True
DisallowStartIfOnBatteries: False
StopIfGoingOnBatteries: False
ExecutionTimeLimit: PT72H
LogonType: Interactive
```

`repo-traffic.exe` is a console program, so expect a console window while it runs (not tested, since the task never fired). To see, run and remove the task:

```powershell
# when it ran last and runs next
Get-ScheduledTask -TaskName repo-traffic | Get-ScheduledTaskInfo
# run it now
Start-ScheduledTask -TaskName repo-traffic
# remove it
Unregister-ScheduledTask -TaskName repo-traffic -Confirm:$false
```

These three were not tested: they act on the task named `repo-traffic`, and the test tasks had another name.

## cron (macOS or Linux)

Not tested. Edit your crontab with `crontab -e` and add a weekly line (Mondays at 09:00):

```text
0 9 * * 1 cd "$HOME/repo-traffic-data" && "$HOME/.local/bin/repo-traffic"
```

cron runs with a short PATH, so give the full path to `repo-traffic` (`command -v repo-traffic` prints it; `~/.local/bin` is where pipx puts it by default), and make sure `gh` is on cron's PATH too. cron skips a run while the machine is off or asleep. If `gh` cannot answer under cron, `run.log` gets a `FAILED CalledProcessError` line ([Getting started](Getting-Started#sign-in-to-gh)).

## systemd user timer (Linux)

A service that runs one snapshot, and a timer that starts it every Monday. `repo-traffic.service`:

```ini
[Unit]
Description=Save GitHub traffic and package downloads (repo-traffic)
Wants=network-online.target
After=network-online.target

[Service]
Type=oneshot
WorkingDirectory=%h/repo-traffic-data
ExecStart=%h/.local/bin/repo-traffic
```

`repo-traffic.timer`:

```ini
[Unit]
Description=Run repo-traffic every Monday

[Timer]
OnCalendar=Mon *-*-* 09:00:00
Persistent=true

[Install]
WantedBy=timers.target
```

`%h` is your home folder. Put `repo_traffic.json` in `~/repo-traffic-data`. `Persistent=true` makes systemd start a missed run when the machine comes back. Install and start it:

```sh
mkdir -p ~/.config/systemd/user ~/repo-traffic-data
cp repo-traffic.service repo-traffic.timer ~/.config/systemd/user/
systemctl --user daemon-reload
systemctl --user enable --now repo-traffic.timer
loginctl enable-linger "$USER"
systemctl --user list-timers repo-traffic.timer
```

`loginctl enable-linger` lets user timers run while you are logged out. What was checked, on systemd 259 under WSL 2: `systemd-analyze --user verify` on both files (with `ExecStart` pointed at a test install) printed no messages, and `systemd-analyze calendar` read the schedule as `Mon *-*-* 09:00:00`. The install commands were not run, because the timer would have started the real tool. Output goes to the journal: `journalctl --user -u repo-traffic.service` (not run).

## launchd agent (macOS)

Not tested; there was no Mac. Save as `~/Library/LaunchAgents/com.example.repo-traffic.plist`, with `you` changed to your user name and the path from `command -v repo-traffic`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
  <key>Label</key>
  <string>com.example.repo-traffic</string>
  <key>ProgramArguments</key>
  <array>
    <string>/Users/you/.local/bin/repo-traffic</string>
  </array>
  <key>WorkingDirectory</key>
  <string>/Users/you/repo-traffic-data</string>
  <key>EnvironmentVariables</key>
  <dict>
    <key>PATH</key>
    <string>/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin</string>
  </dict>
  <key>StartCalendarInterval</key>
  <dict>
    <key>Weekday</key>
    <integer>1</integer>
    <key>Hour</key>
    <integer>9</integer>
    <key>Minute</key>
    <integer>0</integer>
  </dict>
  <key>StandardOutPath</key>
  <string>/Users/you/repo-traffic-data/launchd.log</string>
  <key>StandardErrorPath</key>
  <string>/Users/you/repo-traffic-data/launchd.log</string>
</dict>
</plist>
```

`PATH` must include the folder that holds `gh` (`/opt/homebrew/bin` for Homebrew on Apple silicon, `/usr/local/bin` on Intel Macs). Weekday 1 is Monday. The `launchd.plist` man page says a job whose time passed while the Mac slept starts when it wakes; it says nothing about a Mac that was shut down. Load it, and start it once to check:

```sh
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.example.repo-traffic.plist
launchctl kickstart gui/$(id -u)/com.example.repo-traffic
```

Remove it with `launchctl bootout gui/$(id -u)/com.example.repo-traffic`. The plist was checked only by Python's `plistlib`, which read it as valid.

## After the first scheduled run

Read the last line of `run.log` in the data folder. `ok` is what you want; `partial` names a source that failed and is worth a look if it repeats; `FAILED` means the run stopped ([Commands and options](Commands-And-Options#exit-codes)).
