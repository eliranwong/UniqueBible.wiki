# Requirement for running UBA desktop version on macOS with Apple chip:

Python version 3.10.4

Unique Bible Apple version 30.12

# Install UBA on macOS Big Sur with Latest M1 Chip

Basically, you simply need to download UBA and run it if you have Python and git in place.

Steps to set up for a fresh installation:

1) Install Python Library

We managed to run UBA desktop version with python version 3.10.4 on macOS with Apple chip:

The python version 3.10.4 installer, which we use, was downloaded from https://www.python.org/downloads/

Go to https://www.python.org/downloads/ to download official python installer:

<img width="1440" alt="py1" src="https://user-images.githubusercontent.com/25262722/172159326-c3512ce7-eb2c-4d6c-b2b6-67000aac2bcd.png">

Locate the downloaded file in the "Download" directory:

<img width="535" alt="py2" src="https://user-images.githubusercontent.com/25262722/172159343-b86e177a-61e9-4466-b666-647654cc6ce1.png">

Double-click to install Python Library

<img width="621" alt="py3" src="https://user-images.githubusercontent.com/25262722/172159345-0d77b5a4-f4a8-42e5-8f81-75bb719d0204.png">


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

# Application shortcut

https://github.com/eliranwong/UniqueBible/wiki/Create-an-Executable-Shortcut-on-macOS
