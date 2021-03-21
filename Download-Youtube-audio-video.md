# Download YouTube Audio / Video Files

UniqueBible.app has a built-in browser, which integrates "<a href='https://youtube-dl.org/'>youtube-dl</a>" and "<a href='https://www.ffmpeg.org/'>ffmpeg</a>" to allow users:
* to download YouTube video files
* to convert downloaded YouTube video into mp3 or mp4 formats.

This feature is created for downloading sermons, worship songs, training classes, etc.

# Requirement

To use this UBA feature, you need two utilities 'youtube-dl' and 'ffmpeg'.

From version 22.94, UBA automatically set up 'youtube-dl' for users, but users still need to install 'ffmpeg' themselves.

If you do not have 'ffmpeg' installed, you can still download YouTube videos but you cannot convert them to mp3 audio files.

You may read instructions about installing 'ffmpeg' at: https://github.com/eliranwong/UniqueBible/wiki/Install-ffmpeg

# Built-in YouTube Browser

UBA mini browser allows users:
* to browser YouTube website
* to search for a video in YouTube
* to navigate backward or forward
* to download audio / video directly

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/screenshot_download_youtube_files.png">

# Where is YouTube Downloader?

You can open UBA built-in YouTube Downloader from:

1) Toolbar > YouTube button
2) Right-click context menu > plugins > YouTube Downloader
3) Master Control > Miscellaneous tab > Utilities > YouTube Downloader

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/screenshot_open_youtube_downloader.png">

# How to Download?

To <b>DOWNLOAD</b> an audio / video file for offline use:
1) Search with built-in YouTube browser for a video you want
2) OPEN a single item from search results (<b>You CANNOT download an item from search result page</b>)
3) Use buttons "mp3 / mp4 / video / +" or right-click context menu items to perform a download
- If you use right-click context menu for download, make sure right-click is triggered on area <b>OUTSIDE</b> the video<br>
- Select "Download Options" or "Convert to mp3" or "Convert to mp4"

# Download Options

If you click the "+" button, you can see available download options from a popup window.  Select one and click the "Download" button to start a download.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/youtube_dl_options.png">

# Command Line

* To use command keyword in UniqueBible.app "mp3:::[a_youtube_link]", enter in command line field, e.g.
    > mp3:::https://www.youtube.com/watch?v=CDdvReNKKuk

* To use command keyword in UniqueBible.app "mp4:::[a_youtube_link]", enter in command line field, e.g.
    > mp4:::https://www.youtube.com/watch?v=CDdvReNKKuk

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

