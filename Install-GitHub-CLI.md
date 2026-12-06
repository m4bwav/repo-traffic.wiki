You need the **GitHub CLI** (`gh`), signed in as an account with push access to the repositories you want numbers for. repo-traffic reads GitHub's traffic and release counts through it; GitHub shows traffic only to accounts that can push. Package downloads from npm, NuGet and PyPI need no sign-in.

## Do you already have it?

Open a terminal (Windows: press Start, type `PowerShell`, press Enter. macOS: press Cmd+Space, type `Terminal`, press Enter. Linux: Ctrl+Alt+T) and run:

```sh
gh --version
```

If it prints `gh version` and a number, go to [Sign in](#sign-in). If it prints `'gh' is not recognized` or `command not found`, install it below.

## Windows

1. Go to the official page, <https://cli.github.com/>, and click **Download for Windows**.
2. Run the downloaded `.msi` and keep the default choices.
3. Close the terminal and open a new one.

Or with winget:

```sh
winget install --id GitHub.cli --exact
```

## macOS

Not tested on macOS; written from <https://github.com/cli/cli#installation>, read 2026-12-06. With Homebrew:

```sh
brew install gh
```

## Linux

Not tested on Linux; written from <https://github.com/cli/cli/blob/trunk/docs/install_linux.md>, read 2026-12-06. Debian and Ubuntu need GitHub's package source first; follow the steps on that page, then:

```sh
sudo apt install gh
```

## Sign in

```sh
gh auth login
```

Choose **GitHub.com**, then **HTTPS**, then **Login with a web browser**, and enter the code it shows in the browser. Sign in yourself; never paste a token into a chat.

## Check the install

```sh
gh --version
gh auth status
```

```text
gh version 2.100.0 (2026-09-03)
```

That is from Windows 11 on 2026-12-06. `gh auth status` should show a check mark and "Logged in to github.com".

## If something goes wrong

- `'gh' is not recognized` right after installing: open a new terminal, or restart the agent.
- `gh auth status` says you are not logged in: run `gh auth login` again.
- More in [Troubleshooting](Troubleshooting).
