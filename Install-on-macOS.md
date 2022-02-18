# News! Unique Bible App Webtop Version

Simple to install! Great for Bible Study!

https://github.com/eliranwong/UniqueBible/wiki/Webtop-Version---RECOMMENDED

The have pack everything you needed to run Unique Bible App in our webtop version.  MacOS with Intel and Apple chip, e.g. M1, are supported.

The notes below were written for technical users some time ago.  If they do not work for you, you may try our webtop version just mentioned above.

# Set up "Unique Bible App" on macOS

Basically, you simply need to download UBA and run it if you have Python and git in place.

Steps to set up for a fresh installation:

1) Install Python and git

2) Download UBA

3) Run UBA

# Minimum macOS version:

macOS Sierra (version 10.12) or later

# To macOS Big Sur Users with Latest Apple M1 Chip

https://github.com/eliranwong/UniqueBible/wiki/Install-UBA-on-macOS-Big-Sur-with-Latest-M1-Chip

# To macOS Big Sur Users with Intel Chip

https://github.com/eliranwong/UniqueBible/wiki/Install-UBA-on-macOS-Big-Sur-with-Intel-Chip

# To macOS Big Sur Users with Xcode installed

There is a known issue of running python under macOS Big Sur + Xcode.

We have a tested example on installing UBA on macOS Big Sur:

https://github.com/eliranwong/UniqueBible/wiki/Install-UBA-on-macOS-Big-Sur

# Installation via webtop

Setup and maintenance of UBA are more consistent across difference macOS versions through webtop:

https://github.com/eliranwong/UniqueBible/wiki/Install-on-Arch-Linux-Webtop

If none of the methods mentioned on this page work for you, you should try webtop.  Notes in the above link is written especially for macOS users.

# Prepare for Installation

<b>Get python ready!</b>

UBA is a python-based application, so you need to have Python installed to run UBA.

Minimum Python version for running UBA: 3.7

There are several different ways to install Python, read more information at: https://www.python.org/downloads/

<b>Get git ready! [optional]</b>

There are different ways to download UBA, we use git in the following example.

To install homebrew, run on terminal ("Applications > Utilities > Terminal.app"):

> /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

To install git with homebrew, run: 

> brew install git

Don't want to use git?  You can download a zip package of UBA and unzip it instead of using git:

https://github.com/eliranwong/UniqueBible/archive/master.zip

# Download UBA & Run

You simply need to download and run.  Everything else will be set up for you automatically the first time you run UBA.

This means that you only need to enter 2 command lines on macOS terminal ("Applications > Utilities > Terminal.app").

<b>To download:</b>

> git clone https://github.com/eliranwong/UniqueBible

<b>To run:</b>

> python3 UniqueBible/uba.py

A screenshot is provided here, so you may know what to expect during the first-time setup:

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/mac_download_and_run.png">

UBA should look like this screenshot below the first time you run it:

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/mac_1st_screen.png">

# Desktop Application Shortcut

A desktop shortcut "UniqueBibleApp.sh" is generated for you automatically the first time you run UBA.

The shortcut file added to your UniqueBible directory.

On mac, right click the file UniqueBibleApp.sh, select "Get Info".

<img src="https://github.com/eliranwong/UniqueBible/blob/master/installation/screenshots/mac_shortcut1.png">

In the section "Open with:", select "Terminal.app" as default.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/installation/screenshots/mac_shortcut2.png">

Now, you can double-click the file "UniqueBibleApp.sh" to run the app directly.

# Create a command alias [optional]:

You can run UBA with terminal without typing a fullpath, by creating an alias.

Below is an example:

This example only works if:

1) You use bash (for example, if you use "zsh" on macOS, you need to change "~/.bashrc" to "~/.zshrc")

2) The following example assumes that you install UBA in your home directory.  You need to change the path if you install at a different location.

> echo "alias uba='$HOME/UniqueBible/uba.py'" >> ~/.bashrc

Close and reopen your terminal app, you should then be able to run UBA with this simple command:

> uba

# Trouble-shooting

Our setup script automatically makes file "uba.py" executable, but in case it is not running, you may need to set permission on it manually:

[Edit the path of UniqueBible if it is not installed in your home directory!]

> chmod u+x $HOME/UniqueBible/uba.py
