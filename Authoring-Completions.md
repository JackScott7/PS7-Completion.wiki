# Create completions for your own tool

You can teach PS7-Completion what to suggest for your own command. You do not need to edit the module or change your tool. This guide uses a fictional command called `mytool`.

## 1. Create a completion file

Create a folder named `completions` in your home folder, then create and open a file in it:

```powershell
New-Item -ItemType Directory -Force -Path "$HOME/completions" | Out-Null
notepad "$HOME/completions/mytool.ps1"
```

If Notepad asks to create the file, choose **Yes**. Paste the following into the file and save it:

```powershell
{
    param($Context)

    if ($Context.ArgumentIndex -eq 0) {
        New-PS7CompletionResult -Candidate 'build', 'test', 'deploy' -WordToComplete $Context.WordToComplete
    }
    elseif ($Context.ArgumentIndex -eq 1 -and $Context.PreviousArguments[0] -eq 'deploy') {
        New-PS7CompletionResult -Candidate 'development', 'staging', 'production' -WordToComplete $Context.WordToComplete
    }
}
```

Keep the opening and closing braces: the file must contain one scriptblock. The first list suggests commands after `mytool`. The second list suggests environments after `mytool deploy`.

## 2. Register it

In PowerShell 7, run:

```powershell
Import-Module PS7-Completion
Register-PS7CompletionProvider -Name mytool -CommandName mytool,mytool.exe -Path "$HOME/completions/mytool.ps1"
```

`-Name` is a unique name for the provider. `-CommandName` lists the names you type to run the tool. `-Path` points to the file you just saved. The file is loaded the first time you request a completion.

## 3. Try it

Type `mytool bu` and press **Tab**: it should suggest `build`. Type `mytool deploy sta` and press **Tab**: it should suggest `staging`. You do not need to run either command to test its completion.

## 4. Make it yours and keep it

Replace `mytool` and `mytool.exe` in the registration command with the names of your tool. Give the provider a unique `-Name`, and change the lists in the file to your tool's commands and values. `ArgumentIndex` starts at zero: `0` is the first word after the command, `1` is the second. `PreviousArguments[0]` is the first argument already typed. The helper filters the list as you type and quotes suggestions when needed.

Registration lasts for the current PowerShell session. To load it every time, run `notepad $PROFILE`, create the file if asked, and add these lines (using your own names and path):

```powershell
Import-Module PS7-Completion
Register-PS7CompletionProvider -Name mytool -CommandName mytool,mytool.exe -Path "$HOME/completions/mytool.ps1"
```

Save the profile and open a new PowerShell 7 window. If the profile folder does not exist, create it first with `New-Item -ItemType Directory -Force -Path (Split-Path $PROFILE)`.

## If it does not work

- Check that PS7-Completion is installed and imported, the file path is correct, and `-CommandName` matches the name you type.
- Run `Get-PS7CompletionProvider | Where-Object Name -eq 'mytool'` to check registration and status. Replace `mytool` with your provider name.
- A provider file is loaded once per module instance. After editing it, open a new PowerShell window or register it again with `-Force` and the same command names.
- The provider must return completion results only. Extra output, warnings, and errors cause its results to be discarded. Use `$DebugPreference = 'Continue'` temporarily to see failure details; restore it to `'SilentlyContinue'` afterward.

## More about providers

A provider is trusted PowerShell code running in your session. Keep it fast, local and read-only, and only use code you trust. Registration can replace another module's native completer; the previous completer is not restored automatically.

You can also register an inline `-ScriptBlock` instead of a file. Duplicate provider names require `-Force`, and replacements must keep the same executable names. Another enabled provider cannot own the same command. Executable names cannot be paths or PowerShell aliases; for example, use `sc.exe`, not `sc`.

The context has `WordToComplete`, zero-based `ArgumentIndex`, `PreviousArguments`, `Arguments`, `Values`, `CommandAst`, and `CursorPosition`. Arguments retain their original quoting; values are safely decoded literals. Unsupported expressions do not invoke the provider. See [the context contract](Specification#runtime-contract) for details. Never evaluate arguments, split input on spaces, or execute the command being completed.

## Python scripts: direct and interpreter invocation

Register the script filename once. Put the registration after the module import
in your PowerShell profile to enable it in future sessions:

```powershell
Import-Module PS7-Completion
Register-PS7CompletionProvider -Name mom -CommandName mom.py -Path "$HOME/completions/mom.ps1"
```

The provider file contains a single scriptblock; [examples/mom.ps1](https://github.com/JackScott7/PS7-Completion/blob/main/examples/mom.ps1)
implements the top-level commands and options from the task manager example.
The same provider handles `mom.py a<Tab>` and `python mom.py a<Tab>` (both suggest
`add`). Direct execution requires your existing PATH/PATHEXT/file association
setup; the framework does not change it or execute the script during completion.

The bundled Python provider routes literal `.py` filenames for `python`,
`python.exe`, `python3` and `python3.exe`, including quoted interpreter paths.
Script paths such as `./mom.py` and `"C:/my scripts/mom.py"` match the registered
basename case-insensitively: registering `mom.py` applies to that filename in
any directory, without reading or resolving the script. Use distinct filenames
when different scripts need different providers.

For routed requests, `Arguments`, `Values`, `PreviousArguments` and `ArgumentIndex`
are relative to the script, just as for direct invocation. `CommandAst` remains
the original full invocation and `CursorPosition` remains absolute. Literal
interpreter switches and `-W`/`-X` operands before the script are skipped; `--`
ends interpreter options. Unknown interpreter syntax fails conservatively.
`-c`, `-m` and stdin mode do not route to script providers. `python -m pip`
(also `python -mpip`) delegates to the enabled provider owning `pip`, with the
same target-relative context and completion behavior as direct `pip` invocation.
This includes lazy loading, custom replacement, exclusions and failure handling;
the bundled file is not loaded separately. Script-name completion itself is not added.

Routing requires the bundled `python` provider to remain enabled and unreplaced.
Direct `mom.py` completion remains independent. `py`, wrapper functions/aliases,
and module-mode routing beyond pip are outside this feature. Provider files remain lazy,
and `-Force` replacement updates both invocation forms in the current session.

New-PS7CompletionResult performs literal case-insensitive prefix matching, preserves
case-distinct candidates, escapes PowerShell metacharacters, and limits results to
512. Optional ToolTip and ResultType parameters control presentation. You may return
standard CompletionResult objects directly, but then own insertion safety yourself.
Do not print logs, Write-Host, warnings or other objects: a request with any invalid
output or error is discarded. Debug diagnostics are off by default.

Provider files load once per module instance on first completion. Keep file-scope
work minimal. Custom code is trusted PowerShell code running **in the current
session**, not a sandbox; the framework cannot prevent side effects or forcibly
time out arbitrary callbacks. Custom providers must stay fast, read-only and local.
The private worker/cache API is intentionally not exported as a general code runner.
Processes, services and tasks use a killable worker with a 500 ms shared work
budget. SSH uses a bounded local parser in the current session with cooperative
500 ms traversal checks; filesystem calls cannot be interrupted by these checks.
Bundled queries use a 30-second cache TTL, at most 128 cache entries and 4096
fetched values per query. Worker termination/disposal adds a small amount of time
beyond its deadline.

For bundled contributions, add a registry entry and a provider under Completions.
Registry files must contain data only; all entries validate before any callback is
registered. No custom registry file or module source edit is required for users.

For a local API smoke test (no executable is launched):

```powershell
$line = 'mytool bu'
[System.Management.Automation.CommandCompletion]::CompleteInput($line, $line.Length, $null).CompletionMatches
```

Add tool tests under `tests/Completions` and fixture data under `tests/Fixtures`.
Cover empty prefixes, mixed case, quoted inputs, option values, cursor edits,
missing executables, permission failures and malformed data as applicable.
