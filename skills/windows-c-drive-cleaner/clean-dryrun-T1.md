# Cleanup execution report (20261116-140620)

Mode: **DryRun** | Free before: 8.42 GB | Free after: 8.42 GB | **Freed: 0 B**

## Targets

| Id | Tier | Path | Dirs | Files | Skipped | Failed | Outcome |
|---|---|---|---|---|---|---|---|
| user-temp | T1 | C:\Users\g2911\AppData\Local\Temp | 641 | 1160 | 30 | 6 | dry-run: 641 dirs / 1160 files would go |
| vscode-vsix | T1 | C:\Users\g2911\AppData\Roaming\Code\CachedExtensionVSIXs | 1 | 4 | 0 | 0 | dry-run: 1 dirs / 4 files would go |
| cursor-cacheddata | T1 | C:\Users\g2911\AppData\Roaming\Cursor\CachedData | 7 | 0 | 0 | 0 | dry-run: 7 dirs / 0 files would go |
| cursor-logs | T1 | C:\Users\g2911\AppData\Roaming\Cursor\logs | 10 | 0 | 0 | 0 | dry-run: 10 dirs / 0 files would go |
| nvidia-nsight | T1 | C:\ProgramData\NVIDIA Corporation\Nsight | 2 | 1 | 0 | 0 | dry-run: 2 dirs / 1 files would go |
| vscode-guid-residue | T1 | C:\Users\g2911\.vscode\extensions | 1 | 0 | 0 | 0 | DryRun: 1 pattern-matched dirs handled |
| codex-runtime-backups | T1 | C:\Users\g2911\.cache\codex-runtimes | 2 | 0 | 0 | 0 | DryRun: 2 pattern-matched dirs handled |

## Rejected before touching anything

- **windows-temp** C:\WINDOWS\Temp - outside allow-listed roots (use -AllowOutside to override)
- **pip-cache** C:\Users\g2911\AppData\Local\pip\Cache - path missing or invalid
- **uv-cache** C:\Users\g2911\AppData\Local\uv\cache - path missing or invalid
- **delivery-opt** C:\ProgramData\Microsoft\Windows\DeliveryOptimization\Cache - path missing or invalid

## Item log (skipped / failed / staged / matched)

| Kind | Path | Result |
|---|---|---|
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-0c747352-2d98-46ea-8c2c-d25a3420d646.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-1993014a-6af9-46a8-81a3-69bb025668d6.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-1f1965dd-565d-40d2-a67a-ead09a9e7ee8.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-231917cf-1a2c-487d-9371-7b98af379644.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-36a27e0f-04d4-403d-b3ef-7d70b2a9010b.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-403d1238-9c18-4d2b-ad34-ee120cb48865.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-4732f7c1-55be-4edd-a541-5a8536d26ad3.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-49707825-6175-4b82-9f1b-94c5f0db2933.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-6bea148a-fe4a-445f-b3c3-a3a0654c8670.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-6faeb960-d5b8-4ada-baaf-d1ef3362ee65.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-8240c392-a112-40a9-b3b3-169500334f2f.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-826877db-a9f8-432d-b09b-5d3bfda57e89.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-849252cd-18f7-4198-84af-e831783271f3.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-87cb2696-aad7-4d56-94ed-d94562c61898.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-8a8aa98d-7132-4bac-b5ac-9054bbca667b.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-96cdaace-feed-4be0-8a74-845ff56c7a9f.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-a4c0bd46-3c4b-43ac-8e34-8fd543ed8e31.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-b30cc2a8-9456-4015-b2d1-ba3d0947ef33.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-b86f9833-da81-4710-863d-edaf2d7745f5.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-b8fdb962-aa09-47e1-9932-ffd34451e2a8.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-b91c1d72-a636-4ca6-bbe6-9bc823748524.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-c262995f-1b70-4b25-aa6c-02da3abc490a.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-c69469a7-f593-4d25-8bfd-759773c9a919.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-cbd83991-e2a5-47e9-b22e-47598bdf2e11.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-cc802877-9f06-44c7-b99a-39c6178d469d.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-cf4639d1-9fe7-4d19-8879-fa39fb83620d.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-d2da420c-597d-4103-b4e2-840334e2b828.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-eb6f3d94-35f1-4ebc-a000-d792c3dfa322.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-f3e04ebe-e636-421d-b161-cf5d780bbf50.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-fb55c390-ad73-4e08-a06f-140f6f9dbd6b.ps1 | skipped (running script) |
| match | C:\Users\g2911\.vscode\extensions\.8c3412b8-e0b6-4942-9f7b-90bf1ea30049 | would remove (pattern match) |
| match | C:\Users\g2911\.cache\codex-runtimes\codex-primary-runtime.previous-208874d4-80cf-4ac5-aef0-e448757767f1 | would remove (pattern match) |
| match | C:\Users\g2911\.cache\codex-runtimes\codex-primary-runtime.previous-ef1f5264-1e0f-42a1-81d5-14b4619319bf | would remove (pattern match) |

> Free-space delta is measured, not assumed. In-use files fail individually and are listed.
