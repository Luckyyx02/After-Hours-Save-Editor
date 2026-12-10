# After-Hours-Save-Editor

<div align="center">
  <img src="ui/art/after-hours-wordmark.svg" alt="After Hours Save Lab" width="372">

  <h1>After Hours Save Lab</h1>
  <p><strong>A local Windows editor for GTA VI PC-port saves.</strong></p>
  <p>Open a save · Edit supported data · Export a separate PC-port ZIP</p>
</div>

<p align="center">
  <img alt="Windows desktop app" src="https://img.shields.io/badge/Windows-desktop-18252c?style=flat-square">
  <img alt="PC port saves" src="https://img.shields.io/badge/Target-PC%20port-ff8e82?style=flat-square">
  <img alt="GPL v3 license" src="https://img.shields.io/badge/License-GPL--3.0-75f3e8?style=flat-square">
</p>

> **Unofficial modified version.** This project is based on Save Garage. It is not the official app, and is not made, checked, or supported by NotHGM. It is not affiliated with Rockstar Games or Take-Two Interactive.

## What it does

After Hours Save Lab opens compatible PC-port save files, folders, or ZIPs in a native Windows app. It edits supported values locally, then exports a new ZIP for the selected save slot. Your source save is left untouched.

- No Xbox account sign-in for local file editing.
- Edit supported player, money, inventory, wardrobe, garage, stats, world, and completion data.
- Compare two saves with a read-only progress and parsed-stat comparison.
- Save the PC-port ZIP to a location you choose with the Windows Save As dialog.

The PC-port workflow has been confirmed on the maintainer’s setup. Other PC-port builds may differ. Some save fields remain unknown, read-only, or unverified.

## Quick start

1. Extract the **entire** Windows app folder. Keep `AfterHoursSaveLab.exe` beside its `_internal` folder.
2. Launch `AfterHoursSaveLab.exe` and choose **Open save**.
3. Select a save file, ZIP, or the game’s `7952987A` save folder. Choose a slot if there is more than one.
   If `platform_bad_zip` appears for that folder, choose its `saves` subfolder instead.
4. Make your changes and click **Save edits**.
5. Click **Download PC-port ZIP** in the saved-edits bar, then choose where to save it.

The ZIP is a separate export. Back up the game’s `7952987A` folder before installing it, and close the game before replacing files.

### If an older desktop build will not start

If Windows shows `Failed to resolve Python.Runtime.Loader.Initialize`, close the app, right-click the original app ZIP, open **Properties**, select **Unblock** if shown, and extract the full ZIP again. New builds include a runtime setting for this Windows download mark issue.

### Windows desktop ZIP checksum

`After-Hours-Save-Lab.zip`  
SHA-256: `41D22EF43531ECB5AEFB0B462CD67FE60254A6E58D2EC8CFE1147CEEDFEB3859`

Verify it in PowerShell with `Get-FileHash .\After-Hours-Save-Lab.zip -Algorithm SHA256`.

## Editor categories

| Category | What it changes |
| --- | --- |
| Overview | Shows a summary of the selected save and shortcuts to related pages. |
| Money | Supported cash, bank, savings, and other balances. |
| Guns and ammo | Supported weapons, ammunition, parts, finishes, and variants. |
| Consumables | Supported carried items and quantities. |
| Wardrobe and gear | Supported clothes, outfits, hair, tattoos, and gear, with 3D previews for supported models. |
| Garage | Supported vehicles, customisation, plates, and garage slots, with 3D vehicle previews and a Mod shop for supported models. |
| Stats | Named gameplay stats the editor recognises. |
| Completion | Supported checklist progress, discoveries, activities, and collectibles. |
| World | Supported character and world values, such as abilities, relationship, time, and map data. |
| Teleport | A supported place or position for the next load-in. |
| All stats | A searchable list of recognised stats. |
| Save data | Raw save sections; only selected numeric and true/false fields can be edited. |
| Trophies | Supported trophy progress stored in the save. The game decides whether to award a trophy. |
| Fix a problem | Listed repairs for supported save issues. |

Changes take effect in the exported save after you click **Save edits**. The in-app Help page has more detail and usage notes for each area.

### 3D viewers

Wardrobe and Garage include 3D previews for some clothing, outfit, and vehicle models. Model coverage varies by item. The viewer needs WebGL and an internet connection to load models from Save Garage’s hosted library.

## Compare saves

Choose **Compare saves** in the top bar, select a file or folder for each side, choose a slot on each side, then run the comparison. It is read-only and covers progress plus parsed stat fields. Inventory, clothing, and garage contents are not compared yet.

## Build from source

Requirements: Python 3.13, the Microsoft Edge WebView2 Runtime, and the packages in `requirements.txt` and `requirements-desktop.txt`.

```powershell
py -3.13 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt -r requirements-desktop.txt pyinstaller
scripts\build_native_windows.bat
```

The app is built under `build_after_hours\dist\AfterHoursSaveLab\`.

## Source archive and artwork

The prepared source ZIP omits inherited GTA VI artwork and map media that the project’s [NOTICE](NOTICE) identifies as outside the GPL. It includes the app source, build files, After Hours branding, and license notices. Without separately licensed replacement media, some image areas will be blank.

The full working checkout also contains inherited artwork. Remove or replace any media you do not have permission to redistribute before publishing the checkout itself.

## License and credits

Distributed under GNU GPL v3 with the additional terms in [NOTICE](NOTICE). Keep [LICENSE](LICENSE), [NOTICE](NOTICE), [CREDITS.md](CREDITS.md), and [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md) with redistributed copies.

Based on Save Garage by NotHGM (https://github.com/NotHGM/save-garage)

[Support the original project](https://savegarage.dev/support)
