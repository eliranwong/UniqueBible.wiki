# Terminal Mode

Terminal mode is a command line mode where all input and output is text based. It does not require users to install Qt graphical library, like PySide6, PySide2, or PyQt5. It runs locally without setting up a server. Users do not need a client to access UBA.

It is the simplest way of running UBA on a device.  You can even runs terminal mode on Android via <a href="https://github.com/eliranwong/UniqueBible/wiki/Install-Termux-on-Android">Termux</a> or iOS via [iSH App](https://apps.apple.com/us/app/ish-shell/id1436902243).

Read https://github.com/eliranwong/UniqueBible/wiki/UBA-Run-Modes for running UBA in different modes.

# Requirements

Install python library and git command first

# Set up

1. Download UBA, launch a terminal and run:

> git clone https://github.com/eliranwong/UniqueBible

2. Run UBA:

> cd UniqueBible

> python3 uba.py terminal

# Run with an Initial Command

You can run with an initial command, e.g. John 3

> python3 uba.py terminal John 3

# UBA commands

Terminal mode takes UBA commands to display content.

To get help, enter ".help" to read available commands.

# Quit or Restart

Enter ".quit" to quit UBA

Enter ".restart" to restart UBA

# Update

Close UBA first, by entering ".quit".

Run in terminal:

> git pull
