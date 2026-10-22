# Release evidence

## v0.1.6 - F1/F2 provider contexts

Local validation on 2026-10-23: 350 Pester tests, PSScriptAnalyzer, staged-payload
build and release metadata checks pass on Windows 10.0.26300 / PowerShell 7.6.7.
The public API and inventory remain four commands and 34 providers. Exact subsets
and native snapshots are in [Providers](Providers#f1f2-supported-subsets) and the
[release notes](Release-v0.1.6).

[Release run 39861223746](https://github.com/JackScott7/PS7-Completion/actions/runs/39861223746)
passed and [v0.1.6 was published](https://github.com/JackScott7/PS7-Completion/releases/tag/v0.1.6).
The run passed current/minimum PowerShell checks, exact-EXE install/reinstall,
synthetic 0.1.6-to-0.1.7 upgrade, retained-version/uninstall checks, installed-file
equality and uploaded-asset hash verification. The retained installer result is
Passed on Microsoft Windows 10.0.26100 / PowerShell 7.6.6. Tests ran on a disposable
GitHub-hosted runner, not on the developer workstation. This synthetic upgrade is
not the v0.1-to-v0.5 migration gate.

Downloaded release assets were checked independently against SHA256SUMS.txt.
The installer SHA256 is
`7891860dfb7e0ad3d25c2f621ac2e85b238c4f3a9d8c6b4f97aabb2e50068b1a`.
The generated WinGet metadata matches version 0.1.6 and the installer hash.
The release includes the unsigned Windows x64 EXE, checksums and WinGet metadata;
no module ZIP is published. See the run's release-installer-evidence artifact for
install/reinstall/upgrade/uninstall logs and result.json.

F3-F6, the prescribed reference performance acceptance, broader recovery/tool
compatibility and public WinGet distribution remain open. v0.1.5 performance
numbers are historical and were not remeasured for this patch.

## Historical v0.1.4 release evidence

Scope: normal private patch release, not acceptance of the v0.5/v1.0 milestones.
The earlier [MVP record](https://github.com/JackScott7/PS7-Completion/wiki/MVP-Status) is historical, including its ZIP artifacts.
Current distribution uses only the installer, checksums and WinGet metadata.

Local validation on 2026-10-22: the full 262-test Pester 5.7.1 suite and
PSScriptAnalyzer 1.24.0 pass on PowerShell 7.6.7. This includes direct/hosted Python
script contexts, pip parity, exclusions, replacements, lazy loading, unsafe-input
rejection and failure isolation. Build tests verify staged payloads without ZIPs.

Performance protocol: 30 fresh-process imports and 100 warm requests for each
original provider, Windows 10.0.26300, Intel64 Family 6 Model 186 Stepping 2,
16 logical processors, PowerShell 7.6.7. The module contains all 34 providers.

| Measurement | Median ms | p95 ms |
| --- | ---: | ---: |
| Import | 241.81 | 253.49 |
| SSH static | 3.69 | 5.15 |
| WinGet static | 3.50 | 4.23 |
| Scheduled tasks static | 1.07 | 1.22 |
| Services static | 1.13 | 1.25 |
| Taskkill static | 1.23 | 1.42 |

Warm completion meets the 50 ms target in this sample. Cold import does not meet
the proposed 100 ms target and remains an explicit limitation of this private
patch. These measurements do not certify every new provider or compare directly
with the historical five-provider registry. F3/F4 performance acceptance remains open.

The tag-triggered Release workflow gates publication on current/minimum PowerShell
tests, analyzer checks, exact-EXE silent install/reinstall/upgrade/uninstall,
installed-file equality and downloaded-asset hashes. Its retained installer logs
and result.json provide OS/engine/version evidence. Synthetic next-version upgrade
tests do not substitute for the future v0.1-to-v0.5 migration matrix.

Public WinGet availability, canceled elevation, abrupt interruption, unsupported
platform combinations and every modified-owned-file recovery scenario are not
certified. Custom callbacks remain trusted in-session code. Installer tests run
only on disposable hosted machines, never on the developer workstation.
