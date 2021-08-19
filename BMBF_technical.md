# BMBF
This goes over the workings in BMBF and **NOT** about how to use BMBF. It might get added later on. All the example code in here is made in C# with [SimpleJSON.cs](https://github.com/Bunny83/SimpleJSON/blob/master/SimpleJSON.cs) by [Bunny83](https://github.com/Bunny83)
This is for BMBF 1.15.0 and up. Check history for older Versions
# Overview
- [Where is the Data Saved?](#where-is-the-data-saved)
  - [Beat Saber folder](#beat-saber-folder)
  - [Beat Saber folder](#moddata-folder)
  - [BMBFData folder](#bmbfdata-folder)
- [How to alter the BMBF config](#how-to-alter-the-bmbf-config)
  - [Why does BMBF reject my config?](#why-does-bmbf-reject-my-config)
- [API](#api)
  - [Examples for a POST request](#examples-for-post-request)
# Where is the Data Saved?
Where does BMBF Save which Data? Some Data is saved in the BMBFData Folder and Some in the BeatSaber folder. Which is where will get covered here.
## Beat Saber folder
The Beat Saber folder is at "/sdcard/Android/data/com.beatgames.beatsaber/files". I'll be saying the folder structure from this folder.
In the it data is retained between launches of the game but not reinstalls.
- activated mods are at "/mods".
- libraries that get used by the mods are at "/libs".
- Play time, scores, Player Name, etc. are in the file "/PlayerData.dat". This file must get copied if you want to keep your Scores when you Update.
- your Avatar is in the file "/AvatarData.dat".
- Player Settings, room offset, activated modifiers, custom colors, etc. are in the file "/settings.cfg".
- your Leaderboards (party mode) are in those two files: "/LocalLeaderboards.dat" and "/LocalDailyLeaderboards.dat".
it is **NOT** reccomended to do a game data backup with SideQuest UNLESS you are knowing what you do. since such a backup restores old libraries and mods. so you have to press quick fix in the tools tab of BMBF if your Beat Saber crashes with no mods activated.
## ModData folder
The ModData folder is at "/sdcard/ModData/com.beatgames.beatsaber". I'll be saying the folder structure from this folder.
In the it most things data that is retained between launches of the game is stored.
- Configs of Mods are at "/Configs"
- Data for mods is at "/Mods"
- Songs are at "/Mods/SongLoader/CustomLevels"
- Playlists are in the BPList format in "/Mods/PlaylistManager/Playlists"
- Qosmetics are in the respective folders in "/Mods/Qosmetics"
- Replays are in "/Mods/Replay/replays"
- QuestSounds Sounds are in "/Mods/QuestSounds/sounds"
## BMBFData Folder
In your BMBFData folder at "/sdcard/BMBFData" are all BMBF related things.
- all currently installed (not neccessarily activated) mods are at "/Mods".
- all Playlist Covers are at "/Playlists".
- unmodded Beat Saber apk at "/Backups/beatsaber-unmodded.apk".
- modded Beat Saber apk (isn't used anymore if my research is right. DON'T USE IT) is at "/Backups/beatsaber-modded-donotuse.apk".
- Player Data Backup of unmodded Beat Saber at "/Backups/PlayerData.dat".
- Beat Saber Knowns (SongIDs and Level Packs that are built in Beat Saber; gets redownloaded at BMBF startup; might not exist anymore) "/beatsaber-knowns.json" and https://github.com/BMBF/resources/blob/master/assets/beatsaber-knowns.json .
- BMBF Config at "/config.json" (this is a "uncomplete" version of the config) and at "http://[IP of your Quest]:50000/host/beatsaber/config" (json; always the most recent one).
- Core Mods (mods that install by themselves when BMBF starts up; gets redownloaded every start) at "/core-mods.json" and https://github.com/BMBF/resources/blob/master/com.beatgames.beatsaber/core-mods.json .
- Files that automatically install (via web inteface) at "/extensions.json" and https://github.com/BMBF/resources/blob/master/assets/extensions.json .
- BMBF API (used to check for the BMBF Versions) at "/latestStabelVersion.json" and https://bmbf.dev/stable/json .
- locator asset (used to install asset mods) at "/locator-asset.json" and https://github.com/BMBF/resources/blob/master/assets/locator-assets.json .
- Installed mods at "/modstatus.json" again please use "http://[IP of your Quest]:50000/host/beatsaber/config" (json; always the most recent one) instead
- SyncSaber at "/syncsaberservice.json" "http://[IP of your Quest]:50000/host/beatsaber/config" (json; always the most recent one) can also be used.
- Information about BMBF and Beat Saber version at "/versioninfo.json" and "http://[IP of your Quest]:50000/host/beatsaber/config" (json; always the most recent one)
# How to alter the BMBF config
first you need to get a copy of the config from "http://[IP of your Quest]:50000/host/beatsaber/config" (json format) and store it somewhere. then you can alter the config and put it back into BMBF (same endpoint) but this time with POST. But before you do it you need to change the JSON so BMBF doesn't reject it. You need to get all the Children of the "Config" Property. Example code (the variable 'exe' is the directory the program is executed): 

```csharp
var j = JSON.Parse(File.ReadAllText(exe + "\\tmp\\originalconfig.json"));
File.WriteAllText(exe + "\\Backup\\newconfig.json", j["Config"].ToString());
WebClient client = new WebClient();
client.UploadFile("http://" + IP + ":50000/host/beatsaber/config", "PUT", exe + "\\Backup\\newconfig.json");
```
## Why does BMBF reject my config?
BMBF holds a cached Config. If something that hasn't been registered yet (e. g. a new Song) then BMBF won't apply the config. BMBF also won't apply the config if you try to activate a mod and some other things.
# API
You can always read the api endpoints [here](https://github.com/sidequestlegend/BeatOn/blob/a80e21f9562641831f26a042e6d9a53c0ab4d9bc/BeatOn/Core/BeatOnCore.cs#L590) (Source Code of BeatON; the project BMBF is based on). Endpoints will start with "http://[IP of Quest]:50000/host". You can always get all information you need by a foreach loop in the config of BMBF.
- BMBF config "/beatsaber/config" (GET and PUT)
- get Song cover "/beatsaber/song/cover?songid=[SongID]" (get image) (GET)
- get Playlist Cover "/beatsaber/playlist/cover?playlistid=[PlaylistID]" (GET)
- set Playlist Cover "/beatsaber/playlist/cover?playlistid=[PlaylistID]" (POST)
- get Mod Cover "/beatsaber/mod/cover?modid=[ModID]" (GET)
- upload a file (upload box) "/beatsaber/upload?overwrite" (POST)
- commit config (sync to Beat Saber) "/beatsaber/commitconfig" (POST)
- reload songs folder (if it's not just me reliability is only about 50% - 80%) "/beatsaber/reloadsongfolders" (POST)
- get mod status (BMBF itself) "/mod/status" (GET)
- convert scores from the old to the new format "/beatsaber/convertscores" (POST)
- reload playlists folder "/beatsaber/reloadplaylistsfolder" (POST)
- Reset pending config "/beatsaber/config" (DELETE)
- Get file from Quest "/filesystem?path=[pathToFile]" (GET)
- Create/edit file from Quest "/filesystem?path=[pathToFile]" (PUT)
- Download sync saber songs "/beatsaber/syncsaber/download" (POST)
- get WebServer status "/mod/netinfo" (GET)
- do step 1 of modding "/mod/install/step1" (POST)
- do step 2 of modding "/mod/install/step2" (POST)
- do step 3 of modding "/mod/install/step3" (POST)
- not sure about that but I think it creates the CustomPlaylist Playlist with no Songs in it "/beatsaber/playlist/autocreate" (POST)
- reset assets "/mod/resetassets" (POST)
- Install unmodded Beat Saber "/mod/uninstallbeatsaber" (POST)
- I think this deleted the config or sets it to nothing "/beatsaber/config" ('DELETE' action)
- Get Array all songs "/beatsaber/songs" (GET)
- Get images (idk which images) "/mod/images" (GET)
- Get image (ig from the array you get back above) "/mod/image?filename=[imeageFilename]"
- reload mods "/beatsaber/reloadmods" (POST)
- toggle BMBF power mode "/toggle_power" (POST)
- post logs to BMBF Servers and clear the log "/mod/postlogs" (POST)
- Mapping of Playlist covers "/mod/images" (GET)
- Get Image by filename "/mod/image?filename=[filename]" (GET)
- exit BMBF "/mod/exit" (POST)
- Opens a package on android "/mod/package" (POST)
- Restore the last successfully synced Playlist "/beatsaber/config/restore" (POST)
- Gets something idk what to do with. I think if a update is available "/mod/startupstatus" (GET)
- syncsaber info "/beatsaber/sync" (GET and POST)
- get local BMBF version "/version/local" (GET)
- get latest version (entry 0 from https://bmbf.dev/stable/json) "/version/latest" (GET)
- Disable all mods and delete all mod SO files from the modloader directories "/mod/uninstallmods" (POST)
- Remove all mods "/mod/yeetmods" (POST)
## Examples for request
QuestIP is the IP of the Quest as a String
```csharp
WebClient client = new WebClient();
JSONNode BMBFConfig = JSON.Parse(client.DownloadString("http://" + QuestIP + ":50000/host/beatsaber/config"));
File.WriteAllText("config.json", BMBFConfig["Config"].ToString());
client.QueryString.Add("foo", "foo");
client.UploadFile("http://" + IP + ":50000/host/beatsaber/config", "PUT", "config.json");
client.UploadValues("http://" + QuestIP + ":50000/host/beatsaber/commitconfig", "POST", client.QueryString);

/////////////////////////////////////////////////

WebClient client = new WebClient();
client.UploadData("http://" + QuestIP + ":50000/host/mod/install/step1", "POST", new byte[0]);
```

## Writers
- [ComputerElite](https://github.com/ComputerElite)