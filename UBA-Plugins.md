# TWO Types of Plugins

There are two different plugins in UBA, UBA plugins and UBA context plugins.

Read about UBA context plugins at https://github.com/eliranwong/UniqueBible/wiki/UBA-Context-Plugins

Below is description on UBA plugins.

# UBA Plugins

UBA plugins are plugins accessible through menu.

A valid plugin file should be a python script with file extension ".py".

# File Location

All UBA plugins are placed in folder "plugins" inside UniqueBible home directory.

# Enable Plugins

You need to enable this feature by checking "enablePlugins" on "Set Config Flags" window.

# config.mainWindow

config.mainWindow points to the mainWindow of UBA.  This gives developer an access point of UBA built-in functions.

# An example

A context plugin could be as simple as below, to display a message in a dialog window.

> import config

> config.mainWindow.displayMessage("Testing a plugin!")

# Hide supporting files from menu

You may have multiple files for a plugin and some of which are shared library files, which you do not want to display on menu.

You can do this by placing them into a sub-folder.  Python files placed inside a sub-folder within the directory "plugins" are not displayed on menu.

# An example - Multiple files

In the following illustration, we placed "Backup Notes.py" and "Restore Notes.py" in folder "plugins" but all their supporting files inside a sub-folder named "NotesUtility".

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/plugin_example1.png">

In this case, only "Backup Noes" and "Restore Notes" are displayed on menu.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/plugin_example2.png">

Plugin script can import resources from its supporting files.

For example, in "Restore Notes.py" in the illustration above, we can add:

> from plugins.NotesUtility.download import *

# A real example - Backup / Restore Notes with Google Drive

https://github.com/eliranwong/UniqueBible/wiki/Notes-Backup-with-Google-Drive
