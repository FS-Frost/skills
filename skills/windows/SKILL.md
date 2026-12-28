---
name: windows
description: Makes command-line work on Windows reliable, for people and for agents. Explains which command really runs (alias, function or .exe, PATH order), the quoting and path traps of PowerShell, CMD and Git Bash, and installs, verifies, uses and removes Coreutils for Windows (native ls, grep, find, xargs, head...). Use it when a Unix command is missing or behaves oddly on Windows, when a command works in the terminal but fails in a script or an agent shell, when a quoted pattern or path arrives mangled, or when the user wants Unix tools on Windows without WSL. Not for WSL disks (see the wsl skill). Triggers: "grep is not recognized", "ls -la fails in PowerShell", "rm -rf in PowerShell", "find: unknown predicate", "coreutils", "Microsoft.Coreutils", "coreutils-manager", "Unix commands on Windows", "comandos de Linux en Windows", "/windows".
argument-hint: "[symptom | goal: diagnose | install coreutils | remove coreutils]"
---

# Skill: Windows — command line

Goal: know which command will really run, in which shell, and with which arguments, before trusting its output.

Language: reply in the user's language.

## Rules

- **Reading and diagnosing is free.** Installing, uninstalling, or editing PATH or a profile needs the user's OK first: say what changes in one line.
- **Test in the shell where the command will run.** A result from an interactive terminal proves nothing about a script or an agent shell, and vice versa.
- **Test destructive commands on throwaway files**, never on the user's data.

## 1. Diagnose

PowerShell:

```powershell
$PSVersionTable.PSVersion
Get-Command ls, grep, find, sort -All -ErrorAction Ignore | Format-Table Name, CommandType, Source, Definition
$null -ne (Get-Module PSReadLine)  # False in scripts and most agent shells
```

CMD: `where find`. Git Bash: `type -a find`.

PowerShell resolves alias → function → cmdlet → executable in PATH order. So `ls`, `cat`, `cp`, `mv`, `rm`, `sort`, `tee`, `sleep`, `pwd` and `echo` are PowerShell commands even when an `.exe` with that name is installed. To force the executable, add the extension: `ls.exe -la`, `sort.exe`.

## 2. Pick the shell

| Shell | Good for | Watch out |
|---|---|---|
| Git Bash | Unix pipelines and POSIX scripts. Ships its own GNU tools. | Rewrites arguments that look like Unix paths. |
| PowerShell 7 | Windows administration, objects, registry. | Aliases hide Unix tools; quotes don't protect globs for Coreutils. |
| Windows PowerShell 5.1 | Only when a module requires it. | Same aliases, plus `curl` → `Invoke-WebRequest`. |
| CMD | `.bat` files. | Double quotes only: single quotes are literal characters. |

If an agent already has Git Bash, use it for Unix pipelines: nothing to install.

## 3. Traps

| Symptom | Cause | Fix |
|---|---|---|
| `ls -la` or `rm -rf` fails with a parameter error in PowerShell | They are aliases | `ls.exe -la`; `Remove-Item -Recurse -Force` |
| `> /dev/null` fails with "Could not find a part of the path" in PowerShell | It is a file path there | `> $null` in PowerShell, `> NUL` in CMD, `/dev/null` in Git Bash |
| `cmd /c "..."` from Git Bash opens a CMD banner and runs nothing | Git Bash turned `/c` into a path | `cmd //c "..."`, or prefix with `MSYS_NO_PATHCONV=1` |
| Identical lines don't match, stray `\r` | CRLF line endings | Check with `od -c`, strip with `tr -d '\r'` |
| A just-installed command isn't found | The process kept its old PATH | Open a new terminal. Restart the agent or editor too |

To refresh PATH inside a running PowerShell session:

```powershell
$env:Path = [Environment]::GetEnvironmentVariable('Path','Machine') + ';' + [Environment]::GetEnvironmentVariable('Path','User')
```

## 4. Coreutils for Windows

Microsoft's native build of the uutils commands (Rust): `grep`, `find`, `xargs`, `head`, `tail`, `wc`, `cut`, `tr`, `touch` and more, without WSL.

**Suggest it when** Unix commands are missing in PowerShell or CMD and that keeps getting in the way, above all for an agent whose only shell is PowerShell or CMD. **Don't push it** if Git Bash already covers the need.

Read [reference/coreutils.md](reference/coreutils.md) before installing it, removing it, or using `find`, `xargs` or glob patterns with it.
