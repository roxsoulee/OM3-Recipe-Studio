# OM-3 Recipe Studio v0.9.3 Public Beta

Independent OM SYSTEM OM-3 Recipe JPG / OM Workspace OES tool for Windows.

Internal build: v1.11.4_ImportFixes

## v0.9.3 Fixes

- Open Recipe JPG no longer reads a recipe from edited JPGs that have none (values are read only from the camera's EXIF block).
- Mono OES import keeps Sharpness when `Clearly` is empty.
- Import result window: long file names wrap, larger text, scrolls when needed, Close always visible.
- Save / Delete Preset: a failed file write no longer leaves an unsaved change in the preset list.
- 修正：編輯過的 JPG 不會再被誤讀成配方；黑白 OES 的 Sharpness 正確讀取；匯入視窗更好讀；預設寫檔失敗時清單不變。

## v0.9.2 Fixes

- **Color OES export now keeps Clarity.** v0.9 / v0.9.1 always wrote Sharpness 0 to Color `.oes` files. Re-export Color `.oes` files made with those versions if Clarity matters.
- OES import clamps out-of-range values and lists what was adjusted; incomplete `.oes` files show a clear message.
- Recipe JPGs without a Sharpness / Clarity value: asked once before export.
- 修正：彩色 OES 匯出會正確寫入 Clarity（v0.9／v0.9.1 一律寫 0，請重新匯出）。

## v0.9.1 Fix

- **Save Preset now keeps your presets after the app is closed.** v0.9 stored them in a temporary folder that is deleted on exit; v0.9.1 uses `%APPDATA%\OM3RecipeStudio\user_presets.json`.
- Presets saved in v0.9 were most likely lost when the app closed and cannot be recovered. Please save them again.
- 修正：Save Preset 存的預設，關閉程式後會消失。v0.9 存過的預設大多已經無法救回，請在 v0.9.1 重新存一次。

## What This Is

- A Windows onefile public beta based on independent OM SYSTEM OM-3 testing.
- A Recipe JPG and OM Workspace `.oes` helper for manual Color / Mono recipe workflows.
- Binary-only public beta distribution.

## Features

- Color Recipe editing with 12 Color Profile node sliders.
- Mono Recipe editing with filter, tone, color, grain, and shading controls.
- Open OM-3 Recipe JPG and backfill parameters.
- Export Recipe JPG.
- Import / export OM Workspace `.oes` recipe files.
- Load preview image and compare before / after preview.
- Display WB from loaded JPG / OES; set WB manually on camera.
- Custom output folder.
- Bilingual File / Help menu.
- Updated application / EXE icon.
- Cleaner Color / Mono UI without engineering-style frame labels.
- Unified Recipe JPG / OES import result popup.
- Import popup now uses the imported filename as the main title.
- Removed engineering-style import status labels from popup.
- Unified titlebar icon across app-owned dialogs and popups.
- Save Preset / Export Recipe JPG / import dialogs now use the same app icon.
- Export OES dialog now uses the same rename / timestamp workflow as Export JPG.
- Fixed Traditional Chinese text encoding in Export OES dialog.

## User Guide

See the PDF attached in the GitHub Release:

- `OM3_Recipe_Studio_v0_9_User_Guide_zh-TW.pdf`

## Important Notes

- This tool is not affiliated with, endorsed by, or supported by OM Digital Solutions, OM SYSTEM, Olympus, or OM Workspace.
- Tested for OM SYSTEM OM-3. Compatibility with other OM SYSTEM / Olympus cameras is not guaranteed.
- Preview is approximate. Final color may differ from camera capture or OM Workspace output.
- White Balance is displayed from JPG / OES when available, but it is not written into Recipe JPG. Set WB manually on camera.
- OES import/export is a convenience workflow and is not an official OM Workspace integration.
- The Windows EXE is unsigned. SmartScreen may show a warning.

## Download

Download the Windows ZIP from GitHub Releases:

- `OM3_Recipe_Studio_v0_9_3_Public_Beta_Windows.zip`

SHA256:

```text
3715464F4C48D456B61C074BC1EE277907D3221037269C0BDE0377365F0E9B46  OM3_Recipe_Studio_v0_9_3_Public_Beta_Windows.zip
```

## Bug Reports

Please include:

- Windows version.
- OM-3 firmware version, if relevant.
- Whether the file is Recipe JPG / OES / normal JPG.
- Steps to reproduce.
- Screenshot or error text, if available.

## Copyright

Copyright 2026 ROXSOUL LEE. All rights reserved.

This tool is not affiliated with, endorsed by, or supported by OM Digital Solutions, OM SYSTEM, Olympus, or OM Workspace.

No open-source license is granted for this binary-only public beta.
