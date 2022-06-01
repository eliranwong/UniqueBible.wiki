# Requirement for running UBA desktop version on macOS with Apple chip:

Python version 3.10.4

Unique Bible Apple version 30.12

# Install UBA on macOS Big Sur with Latest M1 Chip

Basically, you simply need to download UBA and run it if you have Python and git in place.

Steps to set up for a fresh installation:

1) Install Python Library

We managed to run UBA desktop version with python version 3.10.4 on macOS with Apple chip:

The python version 3.10.4 installer, which we use, was downloaded from https://www.python.org/downloads/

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
