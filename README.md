# AoE:DE Mod Launcher

A small Windows program to install, switch, update and remove mods for **Age of Empires: Definitive Edition**
(the 2018 remake of the first Age of Empires, Steam version). Version 1.0 was called AoE:DE Mod Manager.

**[Download the latest version from Releases](../../releases/latest)**: one file, `AoEDE Mod Launcher.exe`,
nothing to install.

![The AoE:DE Mod Launcher window with four mods in the list](screenshots/main-window.png)

## Online play

- **Visual mods** (graphics, sounds, interface) can be used in online play.
- **Data mods** (mods that change files in `Data\`, such as `empires.dat`) **will cause the game to crash in
  online play.** Use them in single-player only. Before playing online, untick them and press
  **Apply enabled mods** (or press **Restore originals**).

## What it does

- **Add** a mod from a `.zip` file, or **drag ZIP files onto the mod list**. Only the files that belong in the
  game's folders are used; everything else in the zip is ignored. Mods from the official mod site that come
  with an `SLP` folder are placed in `Assets\SLP` for you.
- Mod info comes from the zip's `mod.txt` (as on the official mod site; older `mod.json` files work too).
- If a zip has no `mod.txt`, the program asks for the mod's **name and a short description** and saves them.
- **Edit** changes a mod's name and description.
- **Updates:** adding a zip with a **newer version** of a mod you already have updates it (the program asks
  first). Same or older versions are refused.
- **Tick** the mods you want and press **Apply enabled mods**. Every game file is backed up before it is
  replaced. While it works, the window is locked and shows the progress, so the game cannot be started halfway.
- **Restore originals** puts every original game file back, checked against its backup.
- **Move up / down** decides which mod wins when two mods change the same file; **Conflicts...** lists them.
- **Remove** moves a mod's folder to the Recycle Bin (untick it and press Apply first).
- **Get Mods** opens the official Age of Empires mod website.
- **Launch Game** starts the game through Steam.
- While the game is running, the program is locked so nothing changes under the game's feet.
- The **Log** (hidden at start) lists everything the program did; the button next to it copies it.

| Edit a mod's name and description | Update a mod to a newer version |
|---|---|
| ![The Edit mod window](screenshots/edit-mod.png) | ![The Update mod question](screenshots/update-mod.png) |

## Install

1. Download `AoEDE Mod Launcher.exe` from **Releases**.
2. Put it in its own folder, for example `Documents\AoEDE Mod Launcher`. Do not put it in the game folder.
3. Double-click it. It creates a `mods` folder next to itself.
   - If Windows shows "Windows protected your PC", click **More info > Run anyway**. The program is not
     code-signed yet, so Windows does not recognise it.
4. Check the **Game folder** at the top. The default is
   `C:\Program Files (x86)\Steam\steamapps\common\AoEDE`; use **Browse...** if yours is elsewhere.

**Updating from 1.0:** put `AoEDE Mod Launcher.exe` in the same folder as `AoEDE_ModManager.exe` and use it
instead; your mods and settings are kept. You can then delete the old exe.

Requirements: Windows 10 or 11 (64-bit) and the Steam version of Age of Empires: Definitive Edition.

## Uninstall

Press **Restore originals**, close the program, then delete its folder. If anything ever looks wrong, Steam can
repair the game: right-click the game > **Properties > Installed Files > Verify integrity of game files**.

## Problems

- *"Windows refused to write a game file"*: close the game, or right-click the program > **Run as administrator**.
- *Everything is greyed out*: the game is running, or the program is still applying mods. Close the game, or
  wait for the bottom line to say it is done.

To report a problem, open a **[bug report](../../issues/new?template=bug_report.yml)**. It asks for the first
line of the program's log (for example `AoE:DE Mod Launcher 1.1 (build 15)`), what you clicked, and what
happened; the copy button next to **Log** copies the whole log for you. A screenshot helps.

## Legal

Free to download and use, see [LICENSE.txt](LICENSE.txt). This program contains no game files.
Age of Empires is a trademark of Microsoft. This project is not affiliated with or endorsed by Microsoft
or World's Edge.
