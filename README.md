# Demii AML Mods & FIFA X16 Mobile — FIFA 16 Mobile

A collection of compiled **Android Mod Loader (AML) mods and FIFA X16 Mobile project data**, published by Demii for the FIFA 16 Mobile / FIFA X16 project.

This repository provides the FIFA X16 AML Android application, its 11 compiled mod libraries, the complete project data package, and release documentation.

## Downloads

The complete release is organised into two GitHub releases.

### 1. FIFA X16 Mobile — Complete Project Data

**Release:** `v1.0.0-data`  
**Archive:** `com.x.demii.veex16.zip` — approximately 242.5 MiB

- [Download FIFA X16 Mobile project data](https://github.com/veedemii/Demii-AML-Mods/releases/download/v1.0.0-data/com.x.demii.veex16.zip)
- [View project data release and notes](https://github.com/veedemii/Demii-AML-Mods/releases/tag/v1.0.0-data)

This archive contains the FIFA X16 Mobile project data files and supporting resources. **The OBB file is not included.** This is a project data package, not a standalone installation package.

### 2. FIFA X16 Mobile (AML) — APK + 11 Compiled Mods

**Release:** `v1.0.0`

Both the installable Android application and the separate compiled mod-library archive are attached to the same release.

**Installable APK:** `X16_Aml1.5.0.apk` — approximately 41.9 MB

[Download FIFA X16 Mobile (AML) APK](https://github.com/veedemii/Demii-AML-Mods/releases/download/v1.0.0/X16_Aml1.5.0.apk)

**Compiled mods archive:** `x16demii_mods.zip` — approximately 3.75 MB

[Download the 11 compiled AML mods](https://github.com/veedemii/Demii-AML-Mods/releases/download/v1.0.0/x16demii_mods.zip)

[View the APK and AML mods release](https://github.com/veedemii/Demii-AML-Mods/releases/tag/v1.0.0)

The ZIP contains all 11 compiled ARM32 shared libraries (`.so` files) listed below. The APK is the installable FIFA X16 AML application; the ZIP is provided separately for the compiled mod libraries.

## FIFA X16 Mobile features

The project data and AML release bring together the FIFA X16 Mobile experience and its integrated modifications, including:

### New game modes
- Manager Career
- Player Career
- Tournament Mode
- Best Teams Tour
- Offline Season

### Career and game mode features
- Automatic saving with multiple save slots across the listed modes.
- Player role and jersey number customisation.
- Match ratings and assist tracking for played matches across the modes.
- Dynamic and interactive news in Career modes.
- Ability to view and edit your own team's lineup and formation; opponent lineups are protected from editing.
- Player transfer system in Career modes.

### Commentary improvements
- League and competition matches are no longer incorrectly identified as friendly matches.
- Improved recognition of competition types and stages, including semi-finals and finals.

### Additional integrated modifications
- Create/Edit Player.
- Create/Edit Team.
- Advanced Settings.
- Xbox-style virtual touchscreen gamepad.
- Enhanced profile menu with additional functions.
- Custom FIFA X16 welcome screen.
- EA Music Trax support for adding your own music.

The aim is to integrate these features into the existing FIFA 16 Mobile environment so they feel like part of the game.

## Included compiled AML mods

| Mod | Compiled file | Category |
| --- | --- | --- |
| DBOverride | `libDBOverride.so` | Database |
| LuaBridge | `libLuaBridge.so` | Development / Integration |
| DB Player Studio | `libdbPlayerStudio.so` | Database / Player Editing |
| DB Settings | `libdbSettings.so` | Database / Settings |
| DB Team Studio | `libdbTeamStudio.so` | Database / Team Editing |
| Virtual Gamepad | `libgamepad.so` | Controls |
| Recorder | `librecorder.so` | Tools / Recording |
| User Music | `libuserMusic.so` | Audio |
| X16 Demii XUI | `libx16DemiiXui.so` | Interface |
| X16 Srv | `libx16Srv.so` | Core / Services |
| X16 Pro Mode | `libx16proMode.so` | Gameplay |

## Compatibility and installation

- The application is intended for the **FIFA 16 Mobile / FIFA X16** project.
- The compiled mod archive contains ARM32 (ELF32 ARM) shared libraries.
- Check the release notes and mod requirements before installation.
- Back up existing game, mod and configuration files before replacing them.
- The project data archive does not include the OBB file.
- Do not assume compatibility with other games, platforms, architectures, or AML builds.

## Special credit — Android Mod Loader

**Prominent credit and thanks to RusJJ, the original creator of Android Mod Loader (AML).** This collection depends on and builds upon the AML project.

- **AML Creator:** [RusJJ](https://github.com/RusJJ)
- **Original Android Mod Loader project:** [AndroidModLoader](https://github.com/RusJJ/AndroidModLoader)

Please support the original AML project and respect its licensing and attribution requirements.

## Maintainer

**Demii**  
Repository: https://github.com/veedemii/Demii-AML-Mods
