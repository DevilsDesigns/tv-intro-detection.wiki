# Welcome to the TV Intro Detection Wiki!
## About our Project

This project tries to detect intros of tv series by comparing two episodes of the same series and trying to find the
largest common subset of frames with a bit of fuzziness.

## Windows Install

**Requirements:**
- You Will Need Powershell (Comes with Windows)
- FFMPEG [Download](https://github.com/BtbN/FFmpeg-Builds/releases/download/latest/ffmpeg-master-latest-win64-gpl.zip)
- Python 3.9 (Google it) (DO NOT USE THE MS STORE it needs to be an .exe)

**Optional**
- git bash

### Setting Up
 1. Open Up powershell
 2. (if you have git bash) Go to the directory where you want to install the repo. IE. `cd C:\Tools` then clone it by `git clone https://github.com/mueslimak3r/tv-intro-detection.git`
 3. Copy all the contents inside the ffmpeg zip in the .bin folder to any directory of your choosing. IE. C:\Tools\ffmpeg
      it should be 3 files name `ffmpeg.exe` `ffplay.exe` `ffprobe.exe`
 4. Set your windows enviroment variables, select the second category, $path, then add your ffmpeg path IE. C:\Tools\ffmpeg. 

**Click Save Then shutdown and re-start powershell.**

**NOTE: Check to make sure its working by typing in `ffmpeg` and if it loads great your set if not check your steps.**

 5. Go to C:\YOUR GITCLONE REPO DIRECTORY\ IE. cd `C:\Tools\tv-intro-detection`
 6. We need to install the requirments. `pip install -r requirements.txt`
 7. Now we need to set the enviroment variable
       `$env:JELLYFIN_URL="http://jellyfindomain:8096"`
       `$env:JELLYFIN_USERNAME="ANY-JELLYFIN-ADMIN-USERNAME"`
       `$env:JELLYFIN_PASSWORD="YOUR-ADMIN-USERNAME-PASSWORD"`

    **JUST A NOTE WHEN YOU CLOSE POWERSHELL THESE ENV WILL NO LONGER BE THERE.**
 8. Run `python jellyfin.py -j -d -l`
 9. If it start running through your directories successfully then sip a cup of coffee and enjoy!