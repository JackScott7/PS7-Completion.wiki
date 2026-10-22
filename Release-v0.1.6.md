# PS7-Completion 0.1.6

This private patch delivers the documented F1/F2 option-value and detailed-context
subsets. It keeps 34 providers and the four-command public API. F3-F6, inherited
release gates and full v0.5 acceptance remain open.

## Completion changes

- SSH -i/-F and WinGet import/export file operands suggest local files and folders
  with safe literal quoting. Attached SSH operands and WinGet --option=value
  preserve the option prefix. SSH -- ends option parsing.
- WinGet source add/list/update/remove/reset/export/edit have separate option
  tables, checked against 1.29.380 help. Types, trust levels and edit explicit
  booleans have finite values. Sources and packages are never queried.
- Schtasks options follow the selected schedule and duration/output combinations.
  Numeric modifiers and quoted comma-separated day/month values are completed.
- sc.exe completes built-in service accounts and local slash-separated service
  dependencies, avoiding duplicates and the service being configured. Interactive
  type refinement preserves the required own/share context.
- Taskkill /FI completes quoted filter names, valid operators and STATUS values.
  Remote contexts omit STATUS/WINDOWTITLE; filters never query process data.
- SSH config parsing handles quoted comments, equals directives and Match all.
  Conditional Include state survives included files. Other conditions are skipped
  without executing commands; Host resets the conditional state.

## Limits and evidence

Local scans skip network paths and reparse points, inspect one directory, cap work
at 4096 entries and check a cooperative 100 ms scan budget. This is not a hard
filesystem-call deadline. Free-form passwords, URLs, dates/times, XPath and filter
values remain free text. Capability snapshots do not certify every native version.
The [supported subsets](Providers#f1f2-supported-subsets) list the precise scope.

Local validation: 350 Pester tests and PSScriptAnalyzer passed on PowerShell 7.6.7,
Windows 10.0.26300. Payload build and release metadata checks passed. [Release CI](https://github.com/JackScott7/PS7-Completion/actions/runs/39861223746)
passed minimum/current PowerShell and the exact installer lifecycle before
publication. Downloaded installer checksums and WinGet version/hash metadata were
also verified. See [release evidence](Release-Status) for the run and installer hash.

Install the Windows x64 EXE from the
[v0.1.6 release](https://github.com/JackScott7/PS7-Completion/releases/tag/v0.1.6),
verify SHA256SUMS.txt, open a new PowerShell 7.4+ session and import the module.
The installer is unsigned. Distribution remains private; generated WinGet metadata
is preparation for future publication, not public WinGet availability.
