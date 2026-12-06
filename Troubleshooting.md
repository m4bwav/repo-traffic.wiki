Errors a missing or wrong prerequisite gives, and their fixes.

## Python

- **`'python' is not recognized as the name of a cmdlet`** (Windows) or **`python: command not found`** (macOS, Linux). Python is missing or not on the PATH. See [Install Python](Install-Python). On macOS and Linux, try `python3`.
- **Typing `python` opens the Microsoft Store.** A Windows shortcut stands in for Python. Install it from python.org ([Install Python](Install-Python#windows)).
- **`SyntaxError` when `repo_traffic.py` starts.** The Python is older than 3.9. Install a newer one.
- **`No such file or directory` for `repo_traffic.py`.** Give the full path to the script inside the plugin folder, or `cd` to that folder first.

## GitHub CLI

- **`'gh' is not recognized`** or **`gh: command not found`**. The GitHub CLI is missing or not on the PATH. See [Install the GitHub CLI](Install-GitHub-CLI), then open a new terminal.
- **`gh auth login` has not been run** or **`HTTP 401`**. Sign in with `gh auth login` ([Sign in](Install-GitHub-CLI#sign-in)).
- **`HTTP 403` or `Must have push access` for a repository's traffic.** The signed-in account cannot push there, and GitHub shows traffic only to accounts that can. Sign in as one that can, or leave that repository out.
