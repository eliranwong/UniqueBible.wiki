# Download YouTube Audio / Video Files

UniqueBible.app supports use of "youtube-dl" to allow users:
* to download YouTube video files into mp4 format
* to download YouTube video files and convert them into a mp3 audio files

This feature is created for downloading sermons, worship songs, traning classes, etc.

# Requirement

To use this UBA feature, you need two utilities 'youtube-dl' and 'ffmpeg'.

From version 22.94, UBA automatically set up 'youtube-dl' for users, but users still need to install 'ffmpeg' themselves.

Read instructions on installing 'ffmpeg' at: https://github.com/eliranwong/UniqueBible/wiki/Install-ffmpeg

# Built-in YouTube Browser

UBA YouTube browser allows users:
* to browser YouTube content
* to search for a video
* to navigate backward or forward
* to download audio / video directly

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/screenshot_download_youtube_files.png">

To <b>DOWNLOAD</b> an audio / video file for offline use:
* Search with built-in YouTube browser for a video you want
* Use buttons, right next to address bars, or right-click context menu items to download
* If you use right-click context menu for download, make sure right-click is triggered on area <b>OUTSIDE</b> the video
* Select "Download Audio in mp3 Format" or "Download Video in mp4 Format"

# Command Line

* To use command keyword in UniqueBible.app "mp3:::[a_youtube_link]", enter in command line field, e.g.
    > mp3:::https://www.youtube.com/watch?v=CDdvReNKKuk

* To use command keyword in UniqueBible.app "mp4:::[a_youtube_link]", enter in command line field, e.g.
    > mp4:::https://www.youtube.com/watch?v=CDdvReNKKuk

# GUI Dialog Box

* Select from menu "Resources > YouTube -> mp3" or "Resources > YouTube -> mp4"
* Enter a link, e.g. https://www.youtube.com/watch?v=CDdvReNKKuk
* Select "OK"

# Storage

All mp4 video files converted are stored in "video" folder inside "UniqueBible.app" application folder.

All mp3 audio files converted are stored in "music" folder inside "UniqueBible.app" application folder.

# Manual Setup of 'youtube-dl'

* Users need to install youtube-dl and ffmpeg before they can run this feature.
* Below are the methods we tested to download youtube-dl and ffmpeg:

    [on Linux]<br>
    - Run in terminal:<br>
    > sudo curl -L https://yt-dl.org/downloads/latest/youtube-dl -o /usr/local/bin/youtube-dl<br>
    > sudo chmod a+rx /usr/local/bin/youtube-dl<br>
    > sudo apt install ffmpeg<br>

    [on Windows]<br>
    - Install "chocolatey" first. read https://chocolatey.org/install<br>
    - open Windows PowerShell (Admin), and run:<br>
    > choco install youtube-dl<br>
    > choco install ffmpeg<br>

    [on macOS]<br>
    - Install "homebrew" first. read https://brew.sh/<br>
    - Run in terminal:<br>
    > brew install youtube-dl<br>
    > brew install ffmpeg<br>

# Upgrade youtube-dl

You may need to update the "youtube-dl" package regularly to keep it working.  There are several ways to upgrade "youtube-dl".  It depends on how you first installed "youtube-dl"

If you used "curl" to install "youtube-dl", run the following line to do the update:<br>
> youtube-dl -U

If you used "pip3" to install "youtube-dl", run the following line to do the update:<br>
> pip3 install --upgrade youtube_dl

If you used "choco" to install "youtube-dl", run the following line to do the update:<br>
> choco upgrade youtube-dl

If you used "brew" to install "youtube-dl", run the following line to do the update:<br>
> brew upgrade youtube-dl

Read http://ytdl-org.github.io/youtube-dl/download.html for details on downloading and updating youtube-dl

