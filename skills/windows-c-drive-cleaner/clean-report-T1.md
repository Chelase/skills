# Cleanup execution report (20261116-141616)

Mode: **Recycle** | Free before: 8.41 GB | Free after: 18.57 GB | **Freed: **

## Targets

| Id | Tier | Path | Dirs | Files | Skipped | Failed | Outcome |
|---|---|---|---|---|---|---|---|
| user-temp | T1 | C:\Users\g2911\AppData\Local\Temp | 646 | 1187 | 28 | 63 | Recycle: dirs=646 files=1187 skipped=28 failed=63 |
| vscode-vsix | T1 | C:\Users\g2911\AppData\Roaming\Code\CachedExtensionVSIXs | 1 | 4 | 0 | 0 | Recycle: dirs=1 files=4 skipped=0 failed=0 |
| cursor-cacheddata | T1 | C:\Users\g2911\AppData\Roaming\Cursor\CachedData | 7 | 0 | 0 | 0 | Recycle: dirs=7 files=0 skipped=0 failed=0 |
| cursor-logs | T1 | C:\Users\g2911\AppData\Roaming\Cursor\logs | 8 | 0 | 0 | 2 | Recycle: dirs=8 files=0 skipped=0 failed=2 |
| nvidia-nsight | T1 | C:\ProgramData\NVIDIA Corporation\Nsight | 0 | 0 | 0 | 3 | Recycle: dirs=0 files=0 skipped=0 failed=3 |
| vscode-guid-residue | T1 | C:\Users\g2911\.vscode\extensions | 1 | 0 | 0 | 0 | Recycle: 1 pattern-matched dirs handled |
| codex-runtime-backups | T1 | C:\Users\g2911\.cache\codex-runtimes | 2 | 0 | 0 | 0 | Recycle: 2 pattern-matched dirs handled |

## Rejected before touching anything

- **windows-temp** C:\WINDOWS\Temp - outside allow-listed roots (use -AllowOutside to override)
- **pip-cache** C:\Users\g2911\AppData\Local\pip\Cache - path missing or invalid
- **uv-cache** C:\Users\g2911\AppData\Local\uv\cache - path missing or invalid
- **delivery-opt** C:\ProgramData\Microsoft\Windows\DeliveryOptimization\Cache - path missing or invalid

## Item log (skipped / failed / staged / matched)

| Kind | Path | Result |
|---|---|---|
| file | C:\Users\g2911\AppData\Local\Temp\.bun-9169970-10d2d8a346f4eb6e.dll | failed: Exception calling "DeleteFile" with "3" argument(s): "The system call level is not correct" |
| file | C:\Users\g2911\AppData\Local\Temp\.bun-9169970-3cba9b8dc4fa4e45.node | failed: Exception calling "DeleteFile" with "3" argument(s): "The system call level is not correct" |
| file | C:\Users\g2911\AppData\Local\Temp\0244691f-baf3-45a8-b3e8-17272edfc762.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\0b6c4b29-bd2c-4424-9376-af21de64ef5d.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\1df49dbf-dcff-4435-a9a0-baafa0347116.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\27742c80-cd7b-4085-89cc-da1a8ec6b269.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\30ed5d43-9a99-4e30-9357-186cb215c5b7.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\3670da4c-51e1-4f3a-aa38-72f88fb57af9.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\4d3ac8e2-f3eb-4550-b9d0-41d5d1d3f813.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\520bbc1e-6e3d-472d-ba5c-7a6e02d1c819.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\5684ff5f-0aea-4a40-b06b-c31104828ab7.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\6eb6c9de-62e0-4cbf-83de-060f02e35e3c.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\74ff46dc-41c5-49ae-b4e6-fc9707caa9cd.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\7767d055-72a0-4a1a-896f-af9786b90146.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\7937d101-208f-4722-a847-7b4e3e014c5a.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\7f48eeaa-51c0-4eb8-9874-c45789215854.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\807be18c-8e28-4d1f-83c1-af88ceafd5de.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\83ca4379-f956-4774-a6ff-1b457ec763d4.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\8a8a66bd-1612-468d-ae10-5b83d71a846f.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\8e5f97e6-f468-4a3c-b32d-be96e03bdba3.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\910b49e3-da0e-4359-8326-84817ef6e028.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\91b5f8cc-e08d-4f25-a110-845da2bd43e0.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\995d7f09-9979-498a-a4ae-499a44a207e1.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\a355e4c0-408e-4872-8945-6979c508fbea.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\a4f511a3-0975-4008-a0ed-5b991aec8474.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\a5024ad4-a89d-47cc-b53c-e39963127c89.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\a80afa56-23d4-47ff-a3d4-cefbc68f3e71.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\adb.log | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\ae8c4091-b33b-4a86-a08f-f1f34955d356.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| dir | C:\Users\g2911\AppData\Local\Temp\aoc_codex_bridge | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| dir | C:\Users\g2911\AppData\Local\Temp\aoc_local_bridge | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| dir | C:\Users\g2911\AppData\Local\Temp\aoc_tunnel_c | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| dir | C:\Users\g2911\AppData\Local\Temp\avd | failed: Exception calling "DeleteDirectory" with "3" argument(s): "This function is not supported on this system" |
| file | C:\Users\g2911\AppData\Local\Temp\b25dcb68-5373-40ed-9c38-82736820b03f.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\b7360498-8c7d-4c4c-9bcb-5802f0c45846.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\c51313bc-59fb-4c50-9333-12b96c55e7ab.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\c90c960a-158b-43fe-a357-d13bea0d2285.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\cc587626-7c58-4b3f-857e-bc0ac3e8fc15.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\devui-devserver.log | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\eeec9587-4f4f-4b19-97de-30d52a066a46.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\fd84fac2-aec4-438e-b9d9-cfa0a0864791.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| file | C:\Users\g2911\AppData\Local\Temp\ffded226-e260-4f2a-beba-ff55238bcb80.tmp | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| dir | C:\Users\g2911\AppData\Local\Temp\hsperfdata_g2911 | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| file | C:\Users\g2911\AppData\Local\Temp\LenovoPcManager.exe_lsf_lenovoid_win.log | failed: Exception calling "DeleteFile" with "3" argument(s): "The process cannot access the file because it is being used by another process" |
| dir | C:\Users\g2911\AppData\Local\Temp\netsimd | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| dir | C:\Users\g2911\AppData\Local\Temp\nsm2A43.tmp | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| dir | C:\Users\g2911\AppData\Local\Temp\opencode | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-1993014a-6af9-46a8-81a3-69bb025668d6.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-1f1965dd-565d-40d2-a67a-ead09a9e7ee8.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-231917cf-1a2c-487d-9371-7b98af379644.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-403d1238-9c18-4d2b-ad34-ee120cb48865.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-4732f7c1-55be-4edd-a541-5a8536d26ad3.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-49707825-6175-4b82-9f1b-94c5f0db2933.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-6bea148a-fe4a-445f-b3c3-a3a0654c8670.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-8240c392-a112-40a9-b3b3-169500334f2f.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-826877db-a9f8-432d-b09b-5d3bfda57e89.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-849252cd-18f7-4198-84af-e831783271f3.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-87cb2696-aad7-4d56-94ed-d94562c61898.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-8a8aa98d-7132-4bac-b5ac-9054bbca667b.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-96cdaace-feed-4be0-8a74-845ff56c7a9f.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-a4c0bd46-3c4b-43ac-8e34-8fd543ed8e31.ps1 | skipped (running script) |
| self | C:\Users\g2911\AppData\Local\Temp\ps-script-b27c520d-3651-48f3-be5b-87a3591d2589.ps1 | skipped (running script) |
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
| dir | C:\Users\g2911\AppData\Local\Temp\Tencent | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| dir | C:\Users\g2911\AppData\Local\Temp\WeixinShare | failed: Exception calling "DeleteDirectory" with "3" argument(s): "This function is not supported on this system" |
| dir | C:\Users\g2911\AppData\Roaming\Cursor\logs\20261116T094146 | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| dir | C:\Users\g2911\AppData\Roaming\Cursor\logs\20261116T143316 | failed: Exception calling "DeleteDirectory" with "3" argument(s): "The system call level is not correct" |
| file | C:\ProgramData\NVIDIA Corporation\Nsight\Nsight_2025.4.0.25287_InstallSummary.xml | failed: Exception calling "DeleteFile" with "3" argument(s): "This function is not supported on this system" |
| dir | C:\ProgramData\NVIDIA Corporation\Nsight\nsight_vse | failed: Exception calling "DeleteDirectory" with "3" argument(s): "This function is not supported on this system" |
| dir | C:\ProgramData\NVIDIA Corporation\Nsight\Vsip | failed: Exception calling "DeleteDirectory" with "3" argument(s): "This function is not supported on this system" |
| match | C:\Users\g2911\.vscode\extensions\.8c3412b8-e0b6-4942-9f7b-90bf1ea30049 | recycled |
| match | C:\Users\g2911\.cache\codex-runtimes\codex-primary-runtime.previous-208874d4-80cf-4ac5-aef0-e448757767f1 | recycled |
| match | C:\Users\g2911\.cache\codex-runtimes\codex-primary-runtime.previous-ef1f5264-1e0f-42a1-81d5-14b4619319bf | recycled |

> Free-space delta is measured, not assumed. In-use files fail individually and are listed.
