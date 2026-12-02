# Changelog

## 0.9.5 Public Beta / Build 1.11.6

- Camera body, internal and lens serial numbers blanked in the bundled template and sample JPGs (same length, no offsets moved); exported Recipe JPGs no longer carry them.
- README credits megapixelroad.com for the monochrome presets the built-in ones are based on.

## 0.9.4 Public Beta / Build 1.11.5

- Main window sized to the monitor work area and centred (no longer clipped on 1440x900 screens).
- Message, Yes/No, text-input, Export Recipe JPG and Recipe JPG import dialogs open centred on the app.
- Import result window is painted before a pending preview render.
- One product name/version; EXE renamed to OM3RecipeStudio.exe; version info updated.
- LICENSE.txt and THIRD_PARTY_NOTICES.txt added; unused optional packages excluded from the EXE.

## v0.9.3 Public Beta / Internal v1.11.4

- Fixed: Open Recipe JPG could read values from JPEG segments after a short EXIF block and treat an edited JPG as a recipe.
- Fixed: Mono OES import read Sharpness as 0 when `Clearly` was present but empty.
- Import result window: wrapping file name, 10 pt text, scrollable content, Close pinned at the bottom.
- Save / Delete Preset: the in-memory list is restored when the preset file cannot be written.

## v0.9.2 Public Beta / Internal v1.11.3n

- Fixed: Color OES export always wrote Sharpness 0, losing Clarity.
- OES import: out-of-range values are clamped and listed; files without a Color / Mono section show a clear message.
- OES import / export windows are centered on the app's screen; shorter export title.
- Recipe JPGs without Sharpness / Clarity: asked once before export (not again after Yes, editing, reset or preset).
- WB display: OM-3 unchanged; other or unknown camera models marked as not verified.

## v0.9.1 Public Beta / Internal v1.11.3m

- Fixed: presets saved with Save Preset disappeared after closing the onefile EXE. They are now stored in `%APPDATA%\OM3RecipeStudio\user_presets.json`.
- On first start, presets left by a crashed or force-closed v0.9 run are copied over. Presets from a normally closed v0.9 run cannot be recovered.
- EXE is no longer UPX-compressed.

## v0.9 Public Beta / Internal v1.11.3l

- Public Windows onefile beta package.
- Recipe JPG open/export.
- OM Workspace OES import/export.
- Color / Mono recipe editing.
- WB display from JPG / OES.
- Custom output folder.
- Bilingual File / Help menu.
- Export naming consistency.
- Removed bottom Export JPG shortcut; JPG export is available from File menu.
- Updated application icon, EXE icon, and desktop shortcut icon support.
- Cleaned public UI frame labels for Color / Mono panels.
- Removed engineering-style Effective status text from Mono Filter UI.
- Unified Recipe JPG and OES import result popup.
- Import popup now uses the imported filename as the main title.
- Removed green import status title / VERIFIED label from import popup.
- Kept WB display and bilingual manual-WB reminder.
- Unified app-owned dialog titlebar icons.
- Replaced app-owned message/input dialogs with icon-aware dialogs where needed.
- Save Preset, Export Recipe JPG, Recipe JPG import, OES import, About, startup, and app-owned warning/info dialogs now share the same app icon.
- Added Rename / timestamp filename dialog for Export OM Workspace Recipe (.oes).
- Export OES now follows the same filename policy as Export Recipe JPG.
- Fixed Traditional Chinese mojibake in the Export OES dialog.
- Public package contains only EXE + OUTPUT.
