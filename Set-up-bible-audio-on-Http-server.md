# Set up bible audio on Http-server

This apply to setup of public server, local server, or running UBA on Android with Termux.

# Download audio bibles to audio folder

1) Run UBA in terminal mode via ssh

> python3 uba.py terminal

2) Run the following command after UBA starts

> .download bible audio

3) Enter a number of your choice, e.g. KJV as illustrated in the screenshot below:

<img width="583" alt="download_bible_audio" src="https://user-images.githubusercontent.com/25262722/196222981-d3c9fb90-6d90-48cd-a25f-f06934ccb15e.png">

# Link Audio Folder for Http Access

> cd UniqueBible/htmlResources

> ln -s ../audio/ audio

# Online Example

https://bible.gospelchurch.uk/index.html?cmd=.audio