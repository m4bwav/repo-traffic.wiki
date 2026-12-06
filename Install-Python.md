You need **Python 3.9 or later** to use repo-traffic. Its script, `repo_traffic.py`, is plain Python with no other packages; the agent runs it to read GitHub traffic and package downloads and save them to CSV.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
python --version
```

On macOS and Linux, try `python3 --version` too. If it prints `Python 3.9` or any later version, skip to [Getting started](Getting-Started). If it prints an older version, or an error such as `'python' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official download page, <https://www.python.org/downloads/windows/>, and click the newest "Windows installer (64-bit)".
2. Run the downloaded file. On the first screen, tick **Add python.exe to PATH** at the bottom, then click **Install Now**.
3. When it says "Setup was successful", click **Close**.
4. Close the terminal and open a new one, so it sees the new PATH.

If you prefer the command line, Windows 10 and 11 ship with winget, Microsoft's package manager, which installs the same python.org build:

```sh
winget install --id Python.Python.3.14 --exact
```

## macOS

Not tested on macOS; written from the official guide at <https://docs.python.org/3/using/mac.html>, read 2026-12-06.

1. Go to <https://www.python.org/downloads/macos/> and download the newest "macOS 64-bit universal2 installer".
2. Open the `.pkg` file and click through the installer.
3. Open a new Terminal window and use `python3` (macOS has no plain `python` command).

## Linux

These steps are for Debian and Ubuntu.

Most Ubuntu and Debian installs already have Python 3. If not:

```sh
sudo apt update
sudo apt install python3 python3-pip
```

Use `python3` where this wiki writes `python`. Other distributions: not tested; use your package manager's `python3` package.

## Check the install

```sh
python --version
```

```text
Python 3.14.6
```

That is from Windows 11 on 2026-12-06; Ubuntu 26.04 printed `Python 3.14.4` for `python3 --version`. Any 3.9 or later works.

## If something goes wrong

- `'python' is not recognized` (Windows) means Python is not on the PATH. Run the installer again, choose **Modify**, then **Next**, and tick **Add Python to environment variables**. Open a new terminal.
- Typing `python` opens the Microsoft Store: that is a Windows shortcut, not Python. Install from python.org as above, or turn the shortcut off in Settings, Apps, Advanced app settings, App execution aliases.
- More in [Troubleshooting](Troubleshooting).
