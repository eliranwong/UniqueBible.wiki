# Terminal Mode

![Android](https://user-images.githubusercontent.com/25262722/195984210-aab8ceec-7034-490d-b459-650eec36cbfc.png)

Terminal mode is a command line mode where all input and output is text based. It does not require users to install Qt graphical library, like PySide6, PySide2, or PyQt5. It runs locally without setting up a server. Users do not need a client to access UBA.

It is the simplest way of running UBA on a device.  You can even run terminal mode on Android via <a href="https://github.com/eliranwong/UniqueBible/wiki/Install-Termux-on-Android">Termux</a> or iOS via [iSH App](https://apps.apple.com/us/app/ish-shell/id1436902243).

Read https://github.com/eliranwong/UniqueBible/wiki/UBA-Run-Modes for running UBA in different modes.

# Requirements

Install python library and git command first

# Set up

1. Download UBA, launch a terminal and run:

> git clone https://github.com/eliranwong/UniqueBible

2. Run UBA:

For users using platforms other than Android Termux:

> cd UniqueBible

> python3 uba.py terminal

For Android Termux users:

> cd UniqueBible

> touch use_system_site_packages

> python3 uba.py terminal

Read more about setting up Termux for UBA at: https://github.com/eliranwong/UniqueBible/wiki/Install-Termux-on-Android

# Run with an Initial Command

You can run UBA without an initial command with:

> python3 uba.py terminal

You can also run UBA with an initial command, e.g. John 3

> python3 uba.py terminal John 3

# Quick Start

To quick start, run:

> .quickstart

# User-interactive Menu

User-interactive menu guides users to use Unique Bible App terminal mode.

To open user-interactive menu, run:

> .menu

# Help Information

To get help, run:

> .help

To read how-to guides, run:

> .howto

# Command Keyword Auto-completion

Terminal mode supports command keyword auto-completion as users type.

<img width="697" alt="Screenshot 2022-09-24 at 16 40 39" src="https://user-images.githubusercontent.com/25262722/192106698-c45e3ef4-7305-47c8-8287-0a3dda99440b.png">

# What is

Entering '.help' command displays a full list of command description.

To display description about a single command keyword, use _whatis::: command keyword, for example:

> _whatis:::BIBLE

<img width="698" alt="Screenshot 2022-09-24 at 17 11 49" src="https://user-images.githubusercontent.com/25262722/192108063-d319e054-704d-4249-a020-ce967b62307d.png">

# Dot Commands

Dot commands are created for running in terminal modes, in addition to standard UBA commands, to check available dot commands, run:

> .dotcommands

# Quit or Restart

Enter ".quit" to quit UBA

Enter ".restart" to restart UBA

# Update

Close UBA first, by entering ".quit".

Run in terminal:

> git pull

# Bible Audio

To support bible audio playback, make sure you have vlc installed.

For examples, to install vlc on macOS, run:

> brew install vlc

to install vlc on <a href="https://github.com/eliranwong/UniqueBible/wiki/Install-Termux-on-Android">Termux</a> (Android), run:

> pkg install vlc

To play available audio in loaded content, run:

> .read

To read a particular passage, use read::: command, e.g.:

> READ:::KJV:::John 3:16-20

To stop audio playback, run:

> .stopaudio

To change vlc playback rate, e.g. to 2.0, run:

> _setconfig:::vlcSpeed:::2.0

Restart to save the settings, run:

> .restart

# Download Resources

To check available downloads, run:

> .download

<img width="623" alt="download1" src="https://user-images.githubusercontent.com/25262722/192340124-a53a4e72-eece-4019-904e-35885a35e369.png">

Available downloads are displayed as commands and highlighted, e.g. to download KJV bible, select the command "DOWNLOAD:::marvelbible:::KJV" and copy it like below:

<img width="622" alt="download2" src="https://user-images.githubusercontent.com/25262722/192340131-784f6170-28ab-4a83-930c-bd33604d21eb.png">

To download, either paste the command and run

<b>OR</b> simply run the ".run" or ".r" command

# Android Features

We support running UBA terminal mode on Android via Termux

Read: https://github.com/eliranwong/UniqueBible/wiki/Install-Termux-on-Android

# Trouble-shooting Startup Freezing

There is a possibility that the files, which keeps users entry records, are broken.  This can cause UBA unable to start as usual.  

One of the possible fixes is to delete all files inside directory "terminal_history" and restart UBA.

# Developer Tools

Terminal mode offers some tools for testing or debugging.

To open developer menu, run:

> .develop

![devloper_tools](https://user-images.githubusercontent.com/25262722/195984908-97915783-ba8a-4f11-9732-b083994fc174.png)

# Suggestion to Windows users

You can run terminal mode on Windows PowerShell or terminal apps.  

However, you may enjoy more features if you use a <a href="https://learn.microsoft.com/en-us/windows/wsl/install">Windows Subsystem for Linux</a> terminal