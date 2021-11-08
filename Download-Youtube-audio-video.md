# Download YouTube Audio / Video Files

UniqueBible.app has a built-in browser, which integrates [yt-dlp](https://github.com/yt-dlp/yt-dlp) and [ffmpeg](https://www.ffmpeg.org/) to allow:
* downloading YouTube video files
* converting downloaded YouTube video into mp3 or mp4 formats

This feature is created for downloading sermons, worship songs, training classes, etc.

# Installation 

yt-dlp should install automatically when running UBA on Linux and Mac.  For Windows, it will need to be manually installed.  See <https://github.com/yt-dlp/yt-dlp> on how to install yt-dlp manually.

See <https://www.ffmpeg.org/download.html> on how to install ffmpeg.  If you do not have 'ffmpeg' installed, you can still download YouTube videos but you cannot convert them to mp3 audio files.

# Built-in YouTube Browser

UBA mini browser allows users:
* to browser YouTube website
* to search for a video in YouTube
* to navigate backward or forward
* to download audio / video directly

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/screenshot_download_youtube_files.png">

# Where is YouTube Downloader?

You can open UBA built-in YouTube Downloader from:

1) Toolbar > YouTube button
2) Right-click context menu > plugins > YouTube Downloader
3) Master Control > Miscellaneous tab > Utilities > YouTube Downloader

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/screenshot_open_youtube_downloader.png">

# How to Download?

To <b>DOWNLOAD</b> an audio / video file for offline use:
1) Search with built-in YouTube browser for a video you want
2) OPEN a single item from search results (<b>You CANNOT download an item from search result page</b>)
3) Use buttons "mp3 / mp4 / video / +" or right-click context menu items to perform a download
- If you use right-click context menu for download, make sure right-click is triggered on area <b>OUTSIDE</b> the video<br>
- Select "Download Options" or "Convert to mp3" or "Convert to mp4"

# Download Options

If you click the "+" button, you can see available download options from a popup window.  Select one and click the "Download" button to start a download.

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/youtube_dl_options.png">

# Command Line

* To use command keyword in UniqueBible.app "mp3:::[a_youtube_link]", enter in command line field, e.g.
    > mp3:::https://www.youtube.com/watch?v=CDdvReNKKuk

* To use command keyword in UniqueBible.app "mp4:::[a_youtube_link]", enter in command line field, e.g.
    > mp4:::https://www.youtube.com/watch?v=CDdvReNKKuk

# Storage

All mp4 video files converted are stored in "video" folder.

All mp3 audio files converted are stored in "music" folder.

