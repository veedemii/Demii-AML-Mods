# Demii AML Mods & FIFA X16 Mobile — FIFA 16 Mobile

A collection of compiled **Android Mod Loader (AML) mods and FIFA X16 Mobile project data**, published by Demii for the FIFA 16 Mobile / FIFA X16 project.

This repository distributes compiled mod files, project data releases and user-facing documentation. Mod source code is not included in the compiled-mod archive.

## Downloads

Two separate downloads are available. They are intentionally published separately:

### 1. FIFA X16 Mobile — Complete Project Data

**Release:** `v1.0.0-data`

**Archive:** `com.x.demii.veex16.zip` — approximately 242.5 MiB

[Download FIFA X16 Mobile project data](https://github.com/veedemii/Demii-AML-Mods/releases/download/v1.0.0-data/com.x.demii.veex16.zip)

[View project data release and notes](https://github.com/veedemii/Demii-AML-Mods/releases/tag/v1.0.0-data)

This archive contains the FIFA X16 Mobile project data files and supporting resources. **The OBB file is not included. The compiled Demii AML mod libraries are also distributed separately** in the AML Mods release below. This is a project data package, not a standalone installation package.

### 2. Demii AML Mods — Compiled Libraries

**Release:** `v1.0.0`

**Archive:** `mods.zip` — approximately 3.75 MB

[Download the 11 compiled AML mods](https://github.com/veedemii/Demii-AML-Mods/releases/download/v1.0.0/mods.zip)

[View AML Mods release and notes](https://github.com/veedemii/Demii-AML-Mods/releases/tag/v1.0.0)

The archive contains all 11 compiled ARM32 `.so` libraries listed below.

## FIFA X16 Mobile features

The project data release includes the FIFA X16 Mobile experience and its integrated modifications, including:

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

- The mods are intended for the **FIFA 16 Mobile / FIFA X16** project.
- The compiled mod archive contains ARM32 (ELF32 ARM) shared libraries.
- Check each mod's requirements and the relevant release notes before installation.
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
