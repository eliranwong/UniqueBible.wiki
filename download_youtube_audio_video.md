# Download YouTube Audio / Video Files

UniqueBible.app supports use of "youtube-dl" to allow users:
* to download video files into mp4 format
* to download video files and convert them into a mp3 audio files

# Setup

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

* Read http://ytdl-org.github.io/youtube-dl/download.html for details on downloading youtube-dl

# Built-in YouTube Browser

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/screenshot_download_youtube_files.png">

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

