# QSU [Download](https://github.com/ComputerElite/QSE)
A Utility to Backup Songs, Zip them to the right name, make a list of all your songs, make and restore Playlist Backups and Delete Playlists with the Song Files. It makes OneClick install via BeatSaver possible.
## How to use
#### Components
![QSU](https://github.com/ComputerElite/wiki/blob/main/QSU/QSU4.png)
1. Output Box
2. Choose your Source Folder
3. Shows your Source Folder
4. Choose your Destination Folder
5. Shows your Destination Folder
6. check to make List of Songs
7. check to only check zip files
8. check to overwrite existing zips
9. check to enable auto mode
10. Start Button
11. Box to put in your Quests IP
12. Box to put in the name for your Playlist Backup
13. Button to Backup Playlists
14. drop down menu to choose your Playlist Backup
15. Button to Restore Playlists
16. Button to load Playlists
17. drop down to choose the Playlist to delete
18. Delete selected Playlist
19. Make a BPList from the selected Playlist.
20. Button to enable/disable OneClick install from QSU Links (Registry gets changed)
21. Button to enable/disable OneClick install from beatsaver (Registry gets changed)
#### Save Songs
Start Quest Song Utilities.exe. Connect your Quest to you PC. Check "Auto Mode (Quest only)" (adb or SideQuest required). Then click start and wait a few minutes (about 1 - 6). After it has finished it'll let you know how many Songs it zipped.
<br/>
<br/>

#### Make Song List
Do everything as above and check "Make List of all songs". This will create a List of all Your Songs with information like Song name, BPM, Song sub name, song author, etc.
<br/>
<br/>

#### How to do Playlist Backups
Enter your Quests IP and a Backup name and click "Backup Playlists". The It'll save your Playlists.

**Note: It Does Not save Songs. Only Playlist Configuration gets saved.**
<br/>
<br/>

#### How to restore Playlists
Enter Your Quests IP and then choose the Backup in the drop down menu. Then press Restore Playlists.

**Note: No Songs get restored. Be sure that you have all Songs that you had when you made the Backup.**
#### How to make BPLists from your Playlists
Enter your Quests IP and click "Load Playlists". Then choose the Playlist you want and click "Make BPList". It'll save a .bplist file in the BPLists folder. 
<br/>
<br/>
#### How to delete Playlists with the Songs
Enter your Quests IP nad click "Load Playlists". Then choose the Playlist you want to delete and click "Delete selected Playlists".
<br/>
<br/>

#### How to enable OneClick Install
Connect your Quest to your PC and open "Quest Song Utilities.exe" everytime you install a Update/move the files you'll get a message that says to enable custom protocols. Click "Enable QSU OneClick install" and yes on everything that appears to enable one click install with the links qsu://[SongKey] e. g. [qsu://abcd](qsu://abcd). Click "Enable BeatSaver OneClick install" and again press yes on everything that appears. After that you will be able to use OneClick install links like [beatsaver://abcd](beatsaver://abcd) to install Songs to your quest. The custom Liks to open the programs don't work because of GitHub.


**THIS IS NOT UNDOABLE**
## What does it do
Pull Scores; Download and Upload BMBF Config; Overwrite files; Read files; Delete Songs; Delete Playlists; Make Registry entrys (controllable by UAC); delete Registry entrys (also UAC; The entries are only by the program);;fd
## Support
#### [Error Codes](https://github.com/ComputerElite/wiki/wiki/Error-Codes)
## Contributers
- darkuni (helped me making the Playlist backuping and restoring possible. Check out his nice program: [Playlist Editor Pro](https://beatsaberquest.com/bmbf/my-tools/playlist-editor-pro/#:~:text=Playlist%20Editor%20Pro%20is%20a,details%20and%20download%20it%20here.))
- rui2015 (helped testing the tool and gave suggestions)
- Bunny83 with [SimpleJSON.cs](https://github.com/Bunny83/SimpleJSON/blob/master/SimpleJSON.cs)

## Writers
- ComputerElite