UBA can support playing mp3 and mp4 files through a VLC player.

Please install the [VLC media player](https://www.videolan.org/vlc/).

After you start UBA, it will install the python-vlc module which will support UBA using VLC.

In the Master Control, you will be able to play mp3 music located in the music folder and mp4 videos in the video folder.

![](https://i.imgur.com/f3zDcls.png)

You can directly launch the media player through the UI.

<img src="https://i.imgur.com/QfTCVt2.png" width="500">

You can launch the media player through the commands:
```
VLC:::
VLC:::music/AmazingGrace.mp3
VLC:::video/ProdigalSon.mp4
```

## Bible rendition narration

UBA supports reading mp3 files for Bible narration.

First download the mp3 files through the menu "Resources/Add/GitHub Bible MP3 Files".

<img src="https://i.imgur.com/OI5uulu.png" width="400">

<br>

<img src="https://i.imgur.com/rKqm9Du.png" width="500">

Select the Bible, then select which books you want to download, then press "Download".  This will take about a minute to download each book.

To read the book, press the speaker icon next to the chapter number.  If there are multiple renditions downloaded for a particular Bible, each rendition will have a speaker.  Hover over the speaker to see the name of the rendition.

<img src="https://i.imgur.com/YFVDogv.png" width="700">

You can also execute the command "READBIBLE:::" to read the currently selected chapter.

## Installing downloaded files from faithcomesbyhearing.com

You can install files downloaded from [faithcomesbyhearing.com](https://www.faithcomesbyhearing.com/) 

All the mp3 files should be placed under audio/bibles/[Bible Text]/[rendition]/

If you download all the mp3 files for a Bible, you'll have 1189 mp3 files in the folder.

## Installing your own Bible mp3 data file rendition

The mp3 files should be placed under audio/bibles/[Bible Text]/[rendition]/[Chapter number]/ (eg audio/bibles/KJV/my-bible-rendition/40/)

Each file should be a recording of a chapter with the filename "[Book number]_[Name][Chapter number].mp3 (eg 40_Matthew001.mp3).  Chapter numbers should be three digits (eg `001`).





