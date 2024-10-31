# Latest Updates

* UniqueBible App is now distributed via PIP package.

* User content is now stored in `~/UniqueBible`, to keep user content intact even the app is upgraded.

To install, for example:

```
cd
mkdir -p UniqueBible
cd Uniquebible
python3 -m venv venv
source venv/bin/activate
pip install --upgrade uniquebible
```

To create a shortcut on macOS / Linux:

```
echo "alias uniquebible='"$(which uniquebible)"'" >> ~/.bashrc
```

For developers:

```
git clone https://github.com/eliranwong/UniqueBible
cd UniqueBible
pip install -e .
```

To run:

```
uniquebible
```

To integrate with ToolMate AI, install in the same environment:

```
pip install --upgrade toolmate[bible]
```

## Migration from Old Versions

1. If you have your previous non-pip versions of UniqueBible App placed at `~/UniqueBible`, remove the directory `~/UniqueBible/plugins` once.  When the latest pip version of UniqueBible App launches, it automatically creates plugins folder for placing user plugins.

2. If you have custom plugins written for UBA versions older than pip packages, you have to correct the import statements related to `uniquebible` package. For example, to import `config` module, we wrote `import config`. To work with the latest UBA package, you need to write `from uniquebible import config`.

3. Built-in plugins and custom plugins are now placed in different directories. Built-in plugins are placed inside the package folder, which are changed with upgrading. Custom plugins should be placed inside subfolders in `~/UniqueBible/plugins`.  Do not place custom plugins in package folders, as they will be deleted during upgrades.

4. Place all database files inside UBA user directory `~/UniqueBible`, particularly `~/UniqueBible/marvelData`. Do not place additional bible modules or database files in the package folder.

# Old Instructions Below - no longer supported

Below are old install instructions, which were written before we distribute UniqueBible App via pip packages, They may not work for the latest codes.

# For Non-technical Users

For non-technical users who do not want to handle command-line tools, we provide step-by-step guide for installing Unique Bible App on Windows and macOS without any command entry.

* Windows: https://github.com/eliranwong/UniqueBible/wiki/Install-UBA-on-Windows

* macOS: https://github.com/eliranwong/UniqueBible/wiki/Install-UBA-on-macOS

# For Technical Users

For technical users, who are comfortable to handle command line tools, please read instructions below.

Unique Bible App desktop version also runs on Linux and ChromeOS, please read links below.

# Our Recommendations

Even on a single operation systems, there are various different ways to get Unique Bible App installed.  This may make it difficult for new UBA users to choose an installation method.  To help you start it quick, we give our recommendations for different platforms at:

https://github.com/eliranwong/UniqueBible/wiki/Recommendations-for-Different-Platforms

You may want to check the link given above before you go through notes below, some of which were written some time ago.

# News! Unique Bible App Webtop Version

Simple to install! Great for Bible Study!

Read more at: https://github.com/eliranwong/UniqueBible/wiki/Webtop-Version---RECOMMENDED

# Installing Unique Bible App

The installation instructions presented below were written for technical users.  If these notes below does not work for you, you may take a look at our newly released webtop version, which is mentioned above.

# Steps

1) [Install Python3](https://github.com/eliranwong/UniqueBible/wiki/Installation#download-uba)

2) [Download UBA](https://github.com/eliranwong/UniqueBible/wiki/Installation#download-uba)

3) [Run UBA](https://github.com/eliranwong/UniqueBible/wiki/Installation#run-uba)

## Install Python3

If you can run 'python3', then it is already installed.  Make sure it is at least version 3.7 by running `python3 -V`.

[Download and install Python3](https://www.python.org/downloads/)

## Download UBA

Download zip:

https://github.com/eliranwong/UniqueBible/archive/main.zip

Then unzip it.

If you want to use git instead, see [Using Git](https://github.com/eliranwong/UniqueBible/wiki/Using-Git)

## Install and run UBA

`UniqueBible/uba.py` (if used git) or `UniqueBible-main/uba.py` (if downloaded zip)

uba.py will perform the following:

1) Set up a virtual environment to run UBA, so to avoid any potential conflict with other python-based software / projects on your device.

2) Install all dependencies required (listed at: https://github.com/eliranwong/UniqueBible/blob/main/requirements.txt)

3) Create application shortcut

4) Download initial content

5) Special tweaks for particular platform, e.g. Linux, Chrome OS

One-off automatic setup is performed the first time you run UBA.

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

# Old macOS

https://github.com/eliranwong/UniqueBible/wiki/Install-on-Old-macOS

# Linux:

https://github.com/eliranwong/UniqueBible/wiki/Install-on-Linux

# Chrome OS:

https://github.com/eliranwong/UniqueBible/wiki/Install-on-Chrome-OS

# Windows Subsystem for Linux (version 2):

https://github.com/eliranwong/wsl2/blob/main/bible_apps/desktop.md

# Running telnet-server on Android device

https://github.com/eliranwong/UniqueBible/wiki/Running-telnet-server-on-Android

# Web Version

Web version runs on all platforms with a web browser.  It is able to run OFFLINE too.

https://github.com/eliranwong/UniqueBible/wiki/Web-Version-%5Bavailable-OFFLINE%5D

# Installation issues

If you have any installation issues, please first refer to [Installation and startup issues](https://github.com/eliranwong/UniqueBible/wiki/Installation-and-startup-issues).  If that does not address it, please [create a new issue](https://github.com/eliranwong/UniqueBible/issues/new).
