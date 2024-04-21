# PS5 Backup Manager

## Overview
<img width="1004" alt="ps5lib" src="https://github.com/SvenGDK/PS-Multi-Tools/assets/84620/4496b964-c72a-4e13-b3bf-c6c0f203eb09">

1. Top Menu Bar
2. Tabs to switch between games/apps/patches
3. Loaded game backups (with right-click context menu)
4. Selected game properties and information

## Load local game & app backups
`Windows`
1. Click on Library -> "Load folder with games and apps" on the top menu
2. Select a folder containing your game/app backups. (backup folders with PARAM.JSON & .pkg format are supported)

`macOS`
1. Click on Library -> "Load backup folder"
2. Select a folder containing your game/app backups.

**Note:** Game or App backups must contain a /sce_sys/param.json file.</br>

## Game / App Library Context Menu Options :
`Windows / macOS`
- Copy (game/app) To -> Copies the selected game to a destination drive or folder
- Play Soundtrack -> Plays the included at9 soundtrack of the game (if available)
- Check for updates -> Checks for available game patches
- Open (game) folder -> Opens the folder containing the game files
- Browse assets -> Opens the assets browser for the selected game

`Windows only`
- Change game/app type -> Changes the "applicationCategoryType" of the selected game or app
- Rename game/app -> Renames the game or app to a desired title for all languages
- Change game/app icon -> Replace the game or app's icon0.png file
- Change game/app background -> Replace the game or app's pic0.png file
- Change game/app soundtrack -> Replace the game or app's snd0.at9 file

## Load installed games & apps over FTP
`Windows only`
1. Enter your PS5 IP & Port in the Settings on the top menu (IP:PORT)
2. Send a payload that enables FTP access
3. Click on Library -> "Load installed games and apps over FTP" on the top menu