# pig

A small version control system inspired by Git, written entirely in POSIX shell (`dash`). It covers the core workflow: creating a repository, staging files, committing snapshots, viewing history, and inspecting or removing files.

Built as a university project at UNSW to practise shell scripting.

## Commands

| Command | Description |
| --- | --- |
| `pigs-init` | Creates an empty repository in a `.pig` directory. |
| `pigs-add <files>` | Stages files by copying them into the index. If a file no longer exists in the working directory but is in the index, it is removed from the index. |
| `pigs-commit -m <message>` | Commits the staged files as a new numbered snapshot. Prints `nothing to commit` if nothing has changed. |
| `pigs-commit -a -m <message>` | Updates already-staged files from the working directory, then commits. |
| `pigs-log` | Prints each commit number and message, newest first. |
| `pigs-show [<commit>]:<file>` | Prints a file as it was in a commit. With no commit number, prints the staged copy from the index. |
| `pigs-rm [--force] [--cached] <files>` | Removes files from the index and the working directory. Refuses if that would lose unsaved changes unless `--force` is used. `--cached` removes the file from the index only. |
| `pigs-status` | Shows the state of each file, for example `untracked`, `added to index`, `same as repo`, or `file changed, changes not staged for commit`. |

Errors are reported in a Git-style format, for example `pigs-init: error: .pig already exists`.

## Requirements

- `dash` at `/bin/dash` (the scripts use `#!/bin/dash`, which is the default `sh` on Debian and Ubuntu)
- Standard Unix tools: `cp`, `cmp`, `cat`, `cut`, `sort`, `uniq`, `mkdir`, `rm`

## Setup

```sh
git clone https://github.com/Rachit-Raturi/pig.git
cd pig/pig
chmod +x pigs-*
export PATH="$PATH:$(pwd)"
```

The commands can then be run from any project directory.

## Example

```sh
mkdir my-project && cd my-project
echo hello > a.txt
echo world > b.txt

pigs-init
# Initialized empty pigs repository in .pig

pigs-add a.txt b.txt
pigs-commit -m "first commit"
# Committed as commit 0

echo more >> a.txt
pigs-status
# a.txt - file changed, changes not staged for commit
# b.txt - same as repo

pigs-commit -a -m "update a"
# Committed as commit 1

pigs-log
# 1 update a
# 0 first commit

pigs-show 0:a.txt
# hello
```

## How it works

Everything is stored in the `.pig` directory:

- `index/` is the staging area, filled by `pigs-add`.
- `commits/<n>/` holds a snapshot of the staged files at commit `n`, plus the commit message in `message/message.txt`.
- `log/log.txt` is the commit history, newest first.
- `status/` holds a scratch file used by `pigs-status`.

The most recently committed copy of each file is also kept at the top level of `.pig`. `pigs-status` and `pigs-rm` use `cmp` to compare the working file, the index and that last commit, which is how they tell whether a change is staged, unstaged or would be lost.

## Limitations

- Works on files in a single directory. Subdirectories are not supported.
- No branches, merging or diffs.
- A commit message is always required, and with `-a` the form is `pigs-commit -a -m <message>`.
- Commits are numbered sequentially from 0 rather than identified by hashes.
