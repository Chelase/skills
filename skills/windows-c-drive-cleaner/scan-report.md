# Drive scan report - C: -OutFile (2026-11-26 22:53:45)

Free space now: **0 B** / total (apparent sizes; NTFS junctions skipped).

Tiers: **T0** info only | **T1** zero-risk debris | **T2** regenerable (check guard) | **T3** judgment per item.

## T1 targets

| Id | Path | Size | Files | Status | Guard |
|---|---|---|---|---|---|
| user-temp | C:\Users\g2911\AppData\Local\Temp | 1.10 GB | 24715 | ok | In-use files fail and are skipped. Exclude ps-script-* (traps #20). If VS Installer was active in the last 48h, first check %TEMP% for its random-name dirs (traps #4). |
| nvidia-nsight | C:\ProgramData\NVIDIA Corporation\Nsight | 170.49 MB | 3 | ok | Installer leftovers only. Do NOT touch ..\NVIDIA\NGX (traps #17). |
| pip-cache | C:\Users\g2911\AppData\Local\pip\Cache | 20.65 MB | 393 | ok | Re-downloaded on demand. |
| windows-temp | C:\WINDOWS\Temp | 12.63 MB | 107 | ok | Needs admin. In-use files skipped. |
| uv-cache | C:\Users\g2911\AppData\Local\uv\cache | 4.13 KB | 7 | ok | Cache only. Do NOT touch ..\uv\python (installed interpreters, T3). |
| vscode-vsix | C:\Users\g2911\AppData\Roaming\Code\CachedExtensionVSIXs | 0 B | 0 | ok | Cached extension installers; safe to drop (traps #15). Note: Roaming path. |
| cursor-logs | C:\Users\g2911\AppData\Roaming\Cursor\logs | 0 B | 0 | ok | Close Cursor first. |
| cursor-cacheddata | C:\Users\g2911\AppData\Roaming\Cursor\CachedData | 0 B | 0 | ok | Close Cursor first. |

## T2 targets

| Id | Path | Size | Files | Status | Guard |
|---|---|---|---|---|---|
| nvm-versions | C:\Users\g2911\AppData\Local\nvm | 6.01 GB | 140196 | ok | Per-version dirs. 'nvm list' shows which one is active - do not delete it (traps #23). |
| jetbrains-local | C:\Users\g2911\AppData\Local\JetBrains | 3.43 GB | 14035 | ok | NEVER delete any LocalHistory folder inside (traps #1). Prefer old-version product dirs. |
| edge-sw | C:\Users\g2911\AppData\Local\Microsoft\Edge\User Data\Default\Service Worker | 2.57 GB | 3890 | ok | Close Edge first. Often 6+ GB (traps #18). |
| ms-playwright | C:\Users\g2911\AppData\Local\ms-playwright | 654.73 MB | 610 | ok | Check pinned browser build in projects first (traps #3); re-download is ~300MB. |
| edge-cache | C:\Users\g2911\AppData\Local\Microsoft\Edge\User Data\Default\Cache | 353.90 MB | 1222 | ok | Close Edge first. |
| edge-code-cache | C:\Users\g2911\AppData\Local\Microsoft\Edge\User Data\Default\Code Cache | 180.84 MB | 3510 | ok | Close Edge first. |
| chrome-sw | C:\Users\g2911\AppData\Local\Google\Chrome\User Data\Default\Service Worker | 62.15 MB | 179 | ok | Close Chrome first. Often much larger than Cache (traps #18). |
| chrome-cache | C:\Users\g2911\AppData\Local\Google\Chrome\User Data\Default\Cache | 37.77 MB | 145 | ok | Close Chrome first; profile data lives elsewhere. |
| wupdate-dl | C:\WINDOWS\SoftwareDistribution\Download | 32.25 MB | 4 | ok | Needs admin; stop wuauserv first or use Disk Cleanup. |
| bun-cache | C:\Users\g2911\.bun\install\cache | 30.39 MB | 452 | ok |  |
| chrome-code-cache | C:\Users\g2911\AppData\Local\Google\Chrome\User Data\Default\Code Cache | 18.46 MB | 225 | ok | Close Chrome first. |
| vscode-cacheddata | C:\Users\g2911\AppData\Roaming\Code\CachedData | 0 B | 0 | ok | Close VS Code first. |
| m2-repo | C:\Users\g2911\.m2\repository | 0 B | 0 | ok | Re-downloads on next build; check for pinned/offline mirrors first. |
| vscode-cache | C:\Users\g2911\AppData\Roaming\Code\Cache | 0 B | 0 | ok | Close VS Code first. |
| cursor-partitions | C:\Users\g2911\AppData\Roaming\Cursor\Partitions | 0 B | 0 | ok | Close Cursor first. |
| go-build | C:\Users\g2911\AppData\Local\go-build | 0 B | 0 | ok | 'go clean -cache' equivalent. |
| cargo-registry | C:\Users\g2911\.cargo\registry | 0 B | 0 | ok | Next offline build re-downloads. Keep if you build with --offline. |
| yarn-cache | C:\Users\g2911\AppData\Local\Yarn\Cache | 0 B | 0 | ok | Yarn 1 layout. Berry uses ..\Yarn\Berry\cache (traps #19). |
| pnpm-store | C:\Users\g2911\AppData\Local\pnpm\store | 0 B | 0 | ok | 'pnpm store prune' is gentler (keeps pinned versions). |
| nuget | C:\Users\g2911\.nuget\packages | 0 B | 0 | ok | Restored on next build (needs network). |
| gradle-caches | C:\Users\g2911\.gradle\caches | 0 B | 0 | ok | Check project Gradle wrapper pin first (traps #3). Does not touch ..\gradle\wrapper. |

## T3 targets

| Id | Path | Size | Files | Status | Guard |
|---|---|---|---|---|---|
| jetbrains-roaming | C:\Users\g2911\AppData\Roaming\JetBrains | 6.24 GB | 9736 | ok | Settings and plugins. Only old-version dirs; verify plugin zips have a Roaming copy (traps #2). |
| android-user | C:\Users\g2911\.android | 6.07 GB | 267 | ok | AVDs, adb keys, debug keystore. Per-item only. |
| android-avd | C:\Users\g2911\.android\avd | 6.06 GB | 85 | ok | Per-item only. Check LastWriteTime - an AVD modified today is in use. Each is 4-6 GB (traps #25). |
| tencent-wechat | C:\Users\g2911\AppData\Roaming\Tencent | 5.98 GB | 14591 | ok | App data, not cache. Prefer WeChat's built-in storage cleanup. |
| wsl-packages | C:\Users\g2911\AppData\Local\Packages | 2.06 GB | 13651 | ok | Find ext4.vhdx; clean inside WSL then 'wsl --shutdown' + compact. Never delete directly. |
| rustup-toolchains | C:\Users\g2911\.rustup\toolchains | 1.43 GB | 65969 | ok | Per-toolchain. 'rustup toolchain list' shows active ones. |
| package-cache | C:\ProgramData\Package Cache | 1.01 GB | 147 | ok | GUID-orphan heuristics are invalid (traps #5). Reversible move -> rebuild test -> delete. MSVC/SDK payloads may be needed by toolchains. |
| docker-local | C:\Users\g2911\AppData\Local\Docker | 32.84 MB | 58 | ok | Never rm. 'docker system prune' / DiskImage compact. |

## T0 targets

| Id | Path | Size | Files | Status | Guard |
|---|---|---|---|---|---|
| nvidia-ngx | C:\ProgramData\NVIDIA\NGX | 1.37 GB | 214 | ok | DLSS neural models. NOT garbage - deleting breaks DLSS (traps #17). |
| recycle-bin | C:\$Recycle.Bin | 5.49 MB | 616 | ok | Emptying needs explicit confirmation (contents may be wanted). |
| svi | C:\System Volume Information | 0 B | 0 | ok | Managed via vssadmin; needs admin and judgment. |

## Not present on this machine

pagefile, hiberfil, swapfile, delivery-opt, yarn-berry-cache, conda-pkgs, android-sdk, docker-progdata, vs-temp, uv-python

> Apparent-size caveat: sums of file lengths; sparse/compressed/0.00GB rows can mislead (traps #12).
> Clean-CDriveTier.ps1 consumes the JSON plan for execution; this report is for humans.
