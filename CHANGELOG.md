# Changelog

## 1.1 (build 15)

AoE:DE Mod Manager is now **AoE:DE Mod Launcher**. To update from 1.0, put the new exe in the same folder as
the old one; your mods and settings are kept.

### How to use

**Adding and managing mods**

- Drag and drop ZIP files onto the mod list (anything else is refused).
- ZIPs from the official mod site (with an `SLP` folder) are placed in `Assets\SLP`.
- Mod info is read from `mod.txt` (`name: ...`, `version: ...` lines, the format of the official mod site).
- A ZIP without `mod.txt` asks for the mod's name and a short description.
- Edit button: change a mod's name and description.
- A ZIP with a newer version updates the installed mod with the same name (asks first; same or older versions
  are refused).

**Applying**

- Apply and Restore originals show their progress; the window, Launch Game included, is locked meanwhile and
  cannot be closed.
- `build.txt` in the game folder is one line: `97381 - 2 Mods applied.` (it starts with the build number, so the
  multiplayer lobby list keeps working).

### Changes

**Window**

- Added copy button for logs in session.
- Striped rows in the mod list and the log.
- The bottom line always shows the latest log entry.

## 1.0 (build 7)

First public version.

- Add mods from `.zip` files, tick them, apply them, restore the original game files at any time.
- Load order with Move up / down, and a conflicts list.
- Remove mods (to the Recycle Bin), Get Mods (official mod website), Launch Game.
- Locked while the game is running.
