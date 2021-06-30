# Install UBA on macOS Big Sur with Latest M1 Chip

Basically, you simply need to download UBA and run it if you have Python and git in place.

Steps to set up for a fresh installation:

1) Install Python Library

We found an issue with Python 3.9.6 at the time of writing this page, but we managed to run UBA with Python 3.8.10, available for download at https://www.python.org/downloads/mac-osx/. Under "Python 3.8.10 - May 3, 2021", you should see two options:

Choose "<a href='https://www.python.org/ftp/python/3.8.10/python-3.8.10-macos11.pkg'>Download macOS 64-bit universal2 installer</a>" if you use latest Apple M1 chip on your device.

Choose "<a href='https://www.python.org/ftp/python/3.8.10/python-3.8.10-macosx10.9.pkg'>Download macOS 64-bit Intel installer</a>" if you use Intel chip on your device.

2) Download git

An easy way to get "git" is to use <a href='https://brew.sh'>Homebrew</a>:

Open your "Terminal" app located in "Applications > Utilites" and run:

> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

> brew install git

3) Download UBA

Open your "Terminal" app located in "Applications > Utilites" and run:

> git clone https://github.com/eliranwong/UniqueBible

4) Run UBA

Open your "Terminal" app located in "Applications > Utilites" and run:

> python3 UniqueBible/uba.py
