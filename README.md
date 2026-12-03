# How To Setup nxnative on Mac

This guides aim to helps someone that completely new to this kind of stuff, don't have access to AI Model / don't know how to operate an AI Model 
and wanted to a non GUI way to do stuff.

*NOTE: This guide assumes you already have your own games and keys prepared. Where to get them is outside its scope.*

Link to the video: https://youtu.be/qLP9pQM2Glc

- Switch 1 BOTW total build time on M2 Pro Mac: ~ 30 minutes
- Switch 2 OOT total build time on M2 Pro Mac: ~ 1 Hour
- macOS version used: 27.2.1
- tools used: https://github.com/seedds/nxnative#how-to-play

You only need to do PART I - II once, after that every time you want to build a new game just repeat PART III / IV!<br>
Feel free to skip one of the prerequisites / part if you already done it!

## 00:00 PART I: prerequisites #1 Xcode

After installing the latest Xcode from the app store, Open Xcode and complete the setup.

next close xcode, and open your terminal and copy paste this and press enter:

```bash
xcode-select -p
```

make sure it doesn't return a text contains word "error" on it.

then copy paste this next and press enter:

```bash
xcodebuild -downloadComponent MetalToolchain
```

## 01:28 PART I: prerequisites #2 Homebrew

https://brew.sh

copy paste this into your terminal and press enter to install Homebrew:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

after the installation is complete, copy the highlighted command on the video from inside your terminal, paste it and press enter.

if everything is correct, copy paste this in your terminal and press enter:

```bash
brew --version
```

it should return a version of your homebrew!

## 02:25 PART I: prerequisites #3 MISE

https://mise.jdx.dev

Install MISE by copy paste this code to your terminal and press enter:

```bash
curl -fsSL https://mise.run | sh
```

after its done you will see a prompt to run a command, copy the highlighted command on the video from inside your terminal, paste it and press enter.

next close your terminal completely and reopen it.

and then copy paste this into your terminal and press enter:

```bash
mise
```

it should return a bunch of text instead of not found!


## 03:03 PART I: prerequisites #4 Python 3.12

next we will install python version 3.12 with MISE, copy paste this command in your terminal and press enter:

```bash
mise use -g python@3.12
```

wait for it to finish, and copy paste this to your terminal and press enter:

```bash
python --version
```

it should return Python 3.12!

## 03:27 PART II: nxnative setup

This section should be very easy!

in your terminal copy paste this command and press enter, wait for the operation to finish:

```bash
git clone https://github.com/seedds/nxnative.git && cd nxnative
```

and then this command, wait for the operation to finish:

```bash
brew install xcodegen zstd glslang
```

and lastly this command:

```bash
python -m pip install lz4 "capstone>=5,<6" fonttools nsz zbic "backports.zstd; python_version < '3.14'"
```

## 04:08 PART III: Building SW 1 Games Into Mac App

First, Put your game in a folder: the game, plus its update and DLC if you have them (.nsp, .xci, .nsz or .xcz) AND Put your prod.keys in a separate folder

MAKE SURE you're current terminal directory is inside nxnative, open your terminal and type:

```bash
SW1=
```

then drag your folder containing the sw 1 games from Finder into the terminal, resulting in a command that looks like:

```bash
SW1=/Users/yourusername/MyGames/BOTW
```

then press enter

note: the users name and the folder name will vary based on your own mac users and your folder name!

and do the same as before for the prod.keys:

```bash
KEYS=
```

resulting in a command that looks like:

```bash
KEYS=/Users/yourusername/MyGames/Keys
```

then press enter

FINALLY, copy and paste this command in your terminal and press enter:

```bash
python scripts/build_ipa_from_nsp.py $SW1 -k $KEYS/prod.keys --platform mac-app
```

And just wait for the process to finish and it will take a while just be patient :)
after the process is done, a new app will be created inside your game folder from earlier!
you can delete the build folder to save some space too.

## 06:29 PART IV: Building SW 2 Games Into Mac App

The process is mostly the same as SW 1, but for SW 2 games you dont need a prod.keys. First, Put your game in a folder: the game (.nup) file

MAKE SURE you're current terminal directory is inside nxnative, open your terminal and type:

```bash
SW2=
```

then drag your folder containing the switch 2 games from finder into the terminal, resulting in a command that looks like:

```bash
SW2=/Users/yourusername/MyGames/OOT
```

then press enter

note: the users name and the folder name will vary based on your own mac users and your folder name!

FINALLY, copy paste this command in your terminal and press enter:

```bash
python scripts/build_ipa_from_nsp.py $SW2 --platform mac-app
```

### END RESULT ###

<p align="center">
  <img width="3840" height="2160" alt="how-to-setup-nxnative-on-mac-complete-guide-v0-58bgvta2vh2i1 png" src="https://github.com/user-attachments/assets/a17379f2-6d47-4e40-b964-1e38c97f1a62" /><br>
  <em>BOTW Update 1.9.0 at 3840x2160 Resolution Running at 60 FPS</em>
</p>
<p align="center">
  <img width="3456" height="1946" alt="how-to-setup-nxnative-on-mac-complete-guide-v0-ch9lvr64vh2i1 png" src="https://github.com/user-attachments/assets/18d9ebd3-6c25-4994-9b71-ccfb158e5cca" /><br>
  <em>OOT 1.0.0 at 3840x2160 Resolution Running at 30 FPS During Gameplay</em>
</p>
<p align="center">
  <img width="3840" height="2160" alt="how-to-setup-nxnative-on-mac-complete-guide-v0-08nyeccewh2i1 png" src="https://github.com/user-attachments/assets/4e154329-75be-40c0-a2d1-9d34f167b3a8" /><br>
  <em>OOT 1.0.0 at 3840x2160 Resolution Running at 60 FPS On UI / Cutscene</em>
</p>

## How To Revert Each Installation

### 1. Xcode

https://freemacsoft.net/appcleaner/

Just drag and drop Xcode app from Applications folder into App Cleaner. It automatically deletes every file related to it.

### 2. Homebrew

a. Remove Homebrew cli and all related data

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/uninstall.sh)"
```

b. keep the Homebrew, remove only what this guide added.

```bash
brew uninstall xcodegen zstd glslang
brew autoremove
```

### 3. Mise

a. Remove the mise CLI and all related data

```bash
mise implode --config
```

b. Remove Individual Tools and its related data, e.g. Python Installation

```bash
mise uninstall python@3.12
```

### 4. nxnative

just delete nxnative folder

### 5. The Switch App

same as Xcode
