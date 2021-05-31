# APK Downgrader
## [Download](https://github.com/ComputerElite/APKDowngrader/releases)
## Content
Please note that the word `official` and `officially` are being used to represent that I/We have approved the downgrade to not be malicious and to work NOT that the app developers encourage downgrading or approved it.

Video Tutorial: https://www.youtube.com/watch?v=28O0ZFeS49w

- [Disclaimer](#disclaimer)
- [Usage](#usage)
   - [Setup the program](#setup-the-program)
   - [How do I downgrade if I have an APK?](#how-do-i-downgrade-if-i-have-an-apk)
   - [How do I downgrade with one click?](#how-do-i-downgrade-with-one-click)
   - [How do I generate downgrade files?](#how-do-i-generate-downgrade-files)
- [Errors](#errors)
- [How does it work?](#how-does-it-work)
- [How to get app removed from supported apps list](#get-own-app-removed-from-officially-supported-downgrades)
- [Submit Downgrade](#submit-downgrade)
- [Supported apps](#officially-supported-app-downgrades) (might be incomplete)
- [XDelta3](#xdelta3)
## Disclaimer
- No one has been banned for downgrading on Oculus Quest yet but it might be able with a very little chance.
- Downgrades can exist which can convert apps to malicious apps. The ones which come with the program are being actively checked.
- Not every app can be downgraded to any version as you need downgrade files, which are provided for some apps (See [Supported apps](#officially-supported-app-downgrades))
## Usage
If you are not using Windows use [the Web Version of APK Downgrader](https://computerelite.github.io/tools/APK_Downgrader_Web/APKDowngrader.html) instead. I can only downgrade but is better than nothing.

**General Info:**
If you want to downgrade an APK you need to get an downgrade file. You can get them from within the program when starting downgrading if the app and downgrade is oficially supported. Otherwise you have to ask someone **you can trust**

If the program freezes at any point in time don't worry. This means it's doing stuff. Just don't close it
### Setup the program
1. [Download the newest `APK.Downgrader.zip` file](https://github.com/ComputerElite/APKDowngrader/releases)
2. once you downloaded the zip right click it in your download folder and click `Extract all`. Then ok and a window should appear in which you can see the exe file for the APK Downgrader
You now set it up successfully.
### How do I downgrade if I have an APK?
1. Open the program
2. Select an APK you want to downgrade via `Choose APK`
3. Put in the target version.
4. Now either check if you can downgrade or click start downgrade (both will check).
5. You may get an window asking you to download an file. Click ok and download the file. Afterwards move it into the DowngradeFiles folder. (for some files the program will download all by itself after you gave it permission)

You now have an APK Named `<Package ID>_<Target Version>.apk` next to the exe in `DowngradedAPKs` you can install (afterwards it'll also get selected). Make sure to uninstall your current version of the app do you don't get [INSTALL_FAILED_VERSION_DOWNGRADE](#install_failed_version_downgrade-on-sidequest-or-adb)

### How do I downgrade with one click?
1. Open the program and close it
2. Now open `appid.txt` next to the exe and edit it's text to the package ID you want t downgrade (default one is `com.beatgames.beatsaber` for Beat Saber)
3. Open the program again and connect your Android Device (e. g. Oculus Quest, Android Phone)
4. Put in your target version
6. Press `Auto Downgrade`
7. You may get an window asking you to download an file. Click ok and download the file. Afterwards move it into the DowngradeFiles folder. (for some files the program will download all by itself after you gave it permission)
8. You'll be asked if you want to keep your app data. This contains scores, saves, ... Press yes if you want to keep them
Now it'll downgrade and install.

### How do I generate downgrade files?
1. Get 2 apks (the one you want to downgrade and the version you want the downgraded one to be)
2. Open the program
3. Hold shift while clicking `Choose APK`
4. Select the apks
5. Click Start Downgrade
6. A message box will appear. Click yes if you have no idea what it means
A file named `<Package ID>_<VERSION>TO<VERSION>.decr` or `<Package ID>_<VERSION>TO<VERSION>.xdelta3` will be in DowngradeFiles next to the exe and in versions.json will now be metadata to the downgrade file

## Errors
#### `The Version downgrade isn't available for those versions.`
This means the downgrading of this app and version to the target version hasn't been checked by trusted people.
It is possible by adding a version to `versions.json` (For that you need some knowledge).

#### `You haven't got <filename> to downgrade your App.`
This means the downgrading of this app and version to the target version has been checked by trusted people but you don't have the downgrading file.
You should get a prompt where you can download the file if the download link has been added to the downgrade entry.

#### `Your APK doesn't match the hash [...] from the apk the person who made the downgrade file has.`
Now two things can happen
a) The downgrade uses XDelta which prevents APK Downgrader from continuing
b) The downgrade uses the old XOR method so you can continue. But the chance is low that it'll work.
You might be able to fix this by getting a fresh copy of the APK

#### `File is used by another process` aka long fat error
Restart the program, selct and apk and then **wait 30 seconds before starting to downgrade**. The Error might not come anymore.
_This error shouldn't appear anymore_

#### `I'm sorry. Due to the source file having to be as big as the target one or bigger to not distribute game code I can't do that for you`
Due to XOR-ing the files to generate downgrade files it is not possible to go from a e. g. 400MB file to a 500 MB file. As if so the downgrade file had to be 500 MB. Try creating the downgrade file with the XDelta3 option,

#### `An Error occured while getting the APK Version. proceeding anyways`
If this error occurrs while using Auto Downgrade then put in your APK Version (the one which is currectly installed on your Android device). Then press Start Downgrade (Not Auto Downgrade). If no error occured then install `<appid>_<version>.apk`

#### `XDelta3 was unable to downgrade your APK.` or `XDelta3 was unable to create a downgrade.`
Something went wrong somewhere. I can#t really help there without chatting with you.

#### `Your APK may be corrupted. Please get a fresh copy of it and try again.`
The program was unable to get your APK Version or APK package name. This is often due to a corrupted APK. Get a fresh copy via your favorite tool (e. g. SideQuest) if you used Start Downgrading. If you used Auto downgrade then just try it a second or third time.

#### `INSTALL_FAILED_VERSION_DOWNGRADE` on Sidequest or ADB
This means you have a version of your app installed which is newer than the one you want to install. Simply uninstall your app before trying to install the downgraded apk (Note: without creating an Game Data Backup in the apps section of Sidequest first you may loose game progress)

#### `Downgraded APK does not exist. Aborting.`
You used Auto pull and the apk was pulled. But once APK Downgrader tried to downgrade the APK some error happened. Usually another error should be above this one explaining what happened.


## How does it work?
a) It XORs the 2 apks to get the differences. Then it just XORs your apk with the downgrading file and you get a downgraded apk without ever downloading it's code. For more info read [this wikipedia article](https://en.wikipedia.org/wiki/XOR_gate) as it's based on XOR (**Note:** this method may contain a small amount of game code. e. g. Beat Saber 1.15.0 to 1.13.2 contains `8.765.543` bytes of code scattered around the downgrade file. The total size is `579.562.808` bytes (`~1,5124 %`)).
b) Some downgrades (especially the newer ones) use [XDelta3](https://github.com/jmacd/xdelta-gpl) to downgrade your App. This has advantages like faster downgrading and a smaller file size for the downgrade. (No game code in the file as the bytes just get moved around instad of changed)

## Get own App removed from officially supported downgrades
Simply open an [GitHub Issue](https://github.com/ComputerElite/APKDowngrader/issues/new?assignees=ComputerElite&labels=App+Removal&template=app-removal.md&title=%5BApp+Removal%5D) and I'll remove all entries of your App as soon as possible and will reject further submissions for your App.
_Please provide a way to verify you own the app_

## Submit Downgrade
First [create your downgrade](#how-do-i-generate-downgrade-files). Then find the downgrade in versions.json and either [open a pull request](https://github.com/ComputerElite/APKDowngrader/compare) or [open an issue](https://github.com/ComputerElite/APKDowngrader/issues/new?assignees=ComputerElite&labels=Downgrade+addition&template=downgrade_addition.md&title=%5BDowngrade+Addition%5D)
_I suggest using Google Drive or Dropbox to upload the downgrades as those allow export of a direct download link so it's easier for users_

## Officially Supported App Downgrades
Be sure to read [the instructions to downgrade and add the files](#usage) first

Btw don't forget: You can downgrade an downgraded APK as well (e.g. downgrade from BS 1.15.0 t0 BS 1.14.0 and then from BS 1.14.0 to 1.12.1)
You can also see the supported versions in the program.
### Beat Saber (`com.beatgames.beatsaber`)
- 1.16.1 (SHA256 `c7ef640d52452cb7d6f0d3f7754e3498b6038b8c67dcba5370cc58ecc220fe74`) to 1.13.2 (SHA256 `cb3157ada1c97e496549ff902b20178f68d803dedd441b5b98c15f6dc3929240`)
- 1.16.1 (SHA256 `c7ef640d52452cb7d6f0d3f7754e3498b6038b8c67dcba5370cc58ecc220fe74`) to 1.16.0 (SHA256 `f4630fdd485467aa907b4d86f0854cebd04625cf572e96143c48395b64aaf2c2`)
- 1.16.0 (SHA256 `f4630fdd485467aa907b4d86f0854cebd04625cf572e96143c48395b64aaf2c2`) to 1.13.2 (SHA256 `cb3157ada1c97e496549ff902b20178f68d803dedd441b5b98c15f6dc3929240`)
- 1.16.0 (SHA256 `f4630fdd485467aa907b4d86f0854cebd04625cf572e96143c48395b64aaf2c2`) to 1.15.0 (SHA256 `0322e433369e45f793f2a90a6183a77eb7f85954384e7bd018c11001db03293d`)
- 1.15.0 (SHA256 `0322e433369e45f793f2a90a6183a77eb7f85954384e7bd018c11001db03293d`) to 1.14.0 (SHA256 `dfa40268dad7f13cae15c66948f5714cb0f407aedb88387e06a873acf3aaa74f`)
- 1.15.0 (SHA256 `0322e433369e45f793f2a90a6183a77eb7f85954384e7bd018c11001db03293d`) to 1.13.2 (SHA256 `cb3157ada1c97e496549ff902b20178f68d803dedd441b5b98c15f6dc3929240`)
- 1.15.0 (SHA256 `0322e433369e45f793f2a90a6183a77eb7f85954384e7bd018c11001db03293d`) to 1.13.0 (SHA256 `3c72b3c724e9eaed5f1d197ba27968faa0c84af9e77129aea2abcbbababff23d`)
- 1.15.0 (SHA256 `0322e433369e45f793f2a90a6183a77eb7f85954384e7bd018c11001db03293d`) to 1.11.1 (SHA256 `64da96887ded46a440de7324ef7df733796b317122b7288215eb063831807303`)
- 1.14.0 (SHA256 `dfa40268dad7f13cae15c66948f5714cb0f407aedb88387e06a873acf3aaa74f`) to 1.13.2 (SHA256 `cb3157ada1c97e496549ff902b20178f68d803dedd441b5b98c15f6dc3929240`)
- 1.14.0 (SHA256 `dfa40268dad7f13cae15c66948f5714cb0f407aedb88387e06a873acf3aaa74f`) to 1.12.1 (SHA `ec28fc190c7a3e7e86049e6711eb969f18e0a496f8c7541d10e402adf42044c7`)
- 1.14.0 (SHA256 `dfa40268dad7f13cae15c66948f5714cb0f407aedb88387e06a873acf3aaa74f`) to 1.11.1 (SHA256 `64da96887ded46a440de7324ef7df733796b317122b7288215eb063831807303`)

# XDelta3
Thanks to the creators of [XDelta3](https://github.com/jmacd/xdelta-gpl) as their tool is also used to create downgrades and downgrade your APK depending on which app and version you're downgrading.

# Writers
- [ComputerElite](https://github.com/ComputerElite)