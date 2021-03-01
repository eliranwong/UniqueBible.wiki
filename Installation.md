# Steps

1) [Install Python3](https://github.com/eliranwong/UniqueBible/wiki/Installation#download-uba)

2) [Download UBA](https://github.com/eliranwong/UniqueBible/wiki/Installation#download-uba)

3) [Run UBA](https://github.com/eliranwong/UniqueBible/wiki/Installation#run-uba)

## Install Python3

If you can run 'python3', then it is already installed.  Make sure it is at least version 3.7 by running `python3 -V`.

[Download and install Python3](https://www.python.org/downloads/)

## Download UBA

Either download zip copy of code or use git.

Downloading zip:

https://github.com/eliranwong/UniqueBible/archive/master.zip

Unzip it into a folder.

Clone with git:

`git clone git@github.com:eliranwong/UniqueBible.git`

If you don't have git yet, [download and install Git](https://git-scm.com/downloads).

## Install and run UBA

`cd UniqueBible-master` (if downloaded zip) or `cd UniqueBible` (if used git) 

`python3 uba.py` 

uba.py will perform the following:

1) Set up a virtual environment to run UBA, so to avoid any potential conflict with other python-based software / projects on your device.

2) Install all dependencies required (listed at: https://github.com/eliranwong/UniqueBible/blob/master/requirements.txt)

3) Create application shortcut

4) Download initial content

5) Special tweaks for particular platform, e.g. Chrome OS

One-off automatic setup is performed the first time you run UBA.

After you have run `python3 uba.py` to start up UBA the first time, you can use `python3 main.py` afterwards for a little faster startup time.

## Download resources

Subsequent download of resources is based on your demand.

When you select a new feature, UBA asks you if you want to install extra resources in case some files are not yet installed.

You can also import tons of third-party resources, created for many different third-party softwares in Unique Bible App.

Therefore, you can have all the best resources centralised in UBA.

Read more: https://github.com/eliranwong/UniqueBible/wiki/Third-party-resources

# Examples on different platforms:

# Windows

https://github.com/eliranwong/UniqueBible/wiki/Install-on-Windows

# macOS

https://github.com/eliranwong/UniqueBible/wiki/Install-on-macOS

# Linux:

https://github.com/eliranwong/UniqueBible/wiki/Install-on-Linux

# Chrome OS:

https://github.com/eliranwong/UniqueBible/wiki/Install-on-Chrome-OS
