# Coreutils for Windows

Source: <https://github.com/microsoft/coreutils>. Microsoft packages uutils `coreutils`, `findutils` and `grep` for Windows. It is in preview: check the README for changes before relying on details below, observed with version 2026.9.3.

## What it gives agents

Agent shells are usually non-interactive, so the PowerShell integration (a PSReadLine hook in the profile) **does not run**.

| Shell | What improves |
|---|---|
| PowerShell, non-interactive | `grep`, `find`, `xargs`, `head`, `tail`, `wc`, `cut`, `tr`, `uniq`, `touch`, `stat`, `du` work by name. `ls`, `cat`, `cp`, `mv`, `rm`, `sort`, `tee` are still aliases: use `ls.exe`, etc. |
| PowerShell, interactive | All of them, aliases included. |
| CMD | All of them, except where a CMD built-in wins (`echo`, `date`, `mkdir`, `rmdir`). |
| Git Bash | Little or nothing: its own GNU tools normally come first. Check with `type -a`. |

## Install

Requires PowerShell 7.4+ (7.6+ recommended). x64 and ARM64.

1. Check for a previous install: `winget list --id Microsoft.Coreutils -e`.
2. Save the current state, to compare later:

   ```powershell
   [Environment]::GetEnvironmentVariable('Path','Machine') | Set-Content <dir>\path-machine-before.txt
   [Environment]::GetEnvironmentVariable('Path','User') | Set-Content <dir>\path-user-before.txt
   if (Test-Path $PROFILE) { Copy-Item $PROFILE <dir>\profile-before.ps1 }
   ```

3. Get the user's OK. Tell them it is a preview, that Windows will show a UAC prompt they must accept, and what changes:
   - `C:\Program Files\coreutils\bin` goes **first** in the machine PATH, so its `find` and `sort` win over the ones in `System32`. They still accept the DOS syntax (`find /c "text" file`, `sort /r file`).
   - A block marked `DO NOT MODIFY -- coreutils` is added to the user's PowerShell profile, which is created if missing.
4. Install:

   ```powershell
   winget install --id Microsoft.Coreutils -e --source winget --accept-package-agreements --accept-source-agreements --disable-interactivity
   ```

5. Open a new terminal, and restart the agent so it inherits the new PATH.

## Verify

- Compare PATH and the profile with the saved copies.
- `coreutils-manager status` lists each command as enabled or disabled.
- In a temporary folder with **two or more** matching files, one of them in a subfolder with a space, run the patterns from the next section. A single matching file hides the glob problem.

## Quoting patterns

Coreutils expands globs itself, and PowerShell drops the quotes before it sees them. With several matches, `find . -name '*.log'` becomes `find . -name a.log b.log` and fails with `unknown predicate`.

| Shell | Pattern that works |
|---|---|
| PowerShell, non-interactive (agents, `.ps1`) | `find . -name '"*.log"'` |
| Same, with a variable | ``find . -name "`"$pattern`""`` |
| PowerShell, interactive | `find . -name '*.log'` |
| CMD | `find . -name "*.log"` |

`grep --include='*.log'` worked without the extra quotes.

## `find` with `xargs`

`find` prints `\` and `xargs` reads it as an escape: `.\b.log` arrives as `.b.log`. Always use null separators, which also protect spaces:

```powershell
find . -name '"*.log"' -print0 | xargs -0 wc -l
```

## Other differences

- Not included: `kill`, `timeout`, `dir`, `more`, `whoami`, `expand`, `dd`, `uname`, and POSIX-only ones such as `chmod`, `chown`, `id`, `nohup`. There is no `sed` or `awk` either.
- `rm` deletes for good, without the recycle bin.
- Creating symbolic links needs Developer Mode or an elevated terminal.

## Adjust or remove

Both change the system: ask for the OK.

- One command: `coreutils-manager disable <name>` (`enable` brings it back).
- Everything: `winget uninstall --id Microsoft.Coreutils -e`. Then check that the PATH entry and the profile block are gone.
