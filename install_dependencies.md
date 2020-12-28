# Install Dependencies

<b>[ESSENTIAL]</b>

> pip3 install PySide2
<br>(PySide2 is required for graphical user interface, used by UniqueBible.app.)

> pip3 install PyPDF2
<br>(PyPDF2 is required for reading text from *.pdf documents.)

> pip3 install python-docx
<br>(python-docx is required for reading text from *.docx documents.)

> pip3 install gdown
<br>(gdown is required for downloading database files from google drive.)

<b>[OPTIONAL]</b>

> pip3 install diff-match-patch<br>
or [on some Linux distro]:<br>
> sudo apt install python3-diff-match-patch
<br>(it is an essential component for advanced verse comparison developed <b>from version 5.7 onwards</b>.)

> pip3 install googletrans<br>
(Install it to enable google-translate of any texts displayed on UniqueBible.app.)<br>
(It is also essentail for translating program interface into user's language.)

> pip3 install pypinyin<br>
(Install it to enable translating Chinese characters into Mandarin pinyin.)

> pip3 install langdetect
<br>(langdetect is required for detecting language for text-to-speech features running on Hebrew / Greek / Chinese texts.)

If you use use <a href='https://www.anaconda.com/'>Anaconda python distribution</a>, use the following commands instead to install dependencies [<a href="https://github.com/eliranwong/UniqueBible/blob/master/installation/mac.md">Click here for an example of installation using Anaconda</a>]:

conda install -c conda-forge pyside2<br>
conda install -c vladsaveliev gdown<br>
conda install -c conda-forge pypdf2<br>
conda install -c conda-forge python-docx<br>
conda install -c conda-forge diff-match-patch<br>
conda install -c conda-forge googletrans<br>

# Dependency to Run YouTube Downloader

Read <a href="https://github.com/eliranwong/UniqueBible/wiki/download_youtube_audio_video">https://github.com/eliranwong/UniqueBible/wiki/download_youtube_audio_video</a>