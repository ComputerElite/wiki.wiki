# My BMBF isn't syncing
## Overwiew
- [Issue identfication](#issue-identification)
- [Fixing the most common issue](#fixing-the-most-common-issue)
   - [Downloading required programs](#downloading-required-programs)
   - [Getting a BMBF log](#getting-a-bmbf-log)
   - [analyzing the log](#analyzing-the-log)
   - [Fixing the issue](#fixing-the-issue)

## Issue identification
If you are syncing on your Quest a red box should pop up saying `Failed to sync`. If it doesn't try to restart your Quest and sync again.

If you are on PC then first check that there **isn't** a red x at the button right. If there is do following:
```
    1. BMBF is opened on your Quest
    2. Your Quest hasn't gone to sleep mode
         _You can avoid that by covering the proximity sensor above the lenses_
  After that, reload BMBF on your PC and try again.
```

Ok so you checked that there is a green wifi symbol at the bottom right and the sync button still isn't going away if you press it? Well then here comes the most likely fix. (If you don't have a syncing issue you are wrong here)

## Fixing the most common issue
### Downloading required programs
Go to the [BMBF Log interpreter repository](https://github.com/ComputerElite/BMBF-Log-interpreter/releases) and download the latest exe (make sure you keep the file).
### Getting a BMBF log
1. Open Sidequest and connect your Quest to your PC.
2. Click the folder icon at the top right.
3. Save `BMBFservice.log` to any folder of your choice.

### Analyzing the log
Open the exe you just downloaded (BMBF.Log.interpreter.exe). Most likely Windows smart screen will pop up. If it does click `more info` and then `run anyways`. After that it'll open a file browser. In that select the BMBF log (`BMBFservice.log`) you just saved. Then press enter and you'll see a lot of stuff scrolling by. You should be able to see something like this at the end:

![BMBF Log interpreter](https://github.com/ComputerElite/wiki/blob/main/BMBFGuides/BMBFLogInterpreter.png)

### Fixing the issue
1. Open Sidequest again and click the folder at the top right
2. Open the folder `BMBFData` and then `CustomSongs`
3. In there delete all the folders listed in BMBF Log interpreter under the list `Unsupported Cover formats (delete those songs)` (If you can't find a folder then skip it. It's probably already deleted)
4. [optional] [Create a Playlist Backup with BMBF Manager](https://github.com/ComputerElite/wiki/wiki/BM#how-to-do-playlist-backups)
5. Open BMBF (either on your PC or Quest) and go to the `tools` tab. In there press `reload songs folder` and wait until your songs have reloaded.
6. [optional] [Restore the Playlist Backup created with BMBF Manager](https://github.com/ComputerElite/wiki/wiki/BM#how-to-restore-playlists)
7. Try to sync.

Still problems? Ask on [the BSMG Discord server](https://discord.gg/beatsabermods)

## Researched by
- [Rui2015](https://github.com/rui2015)
- [ComputerElite](https://github.com/ComputerElite)

## Writers
- [ComputerElite](https://github.com/ComputerElite)