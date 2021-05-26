# Options of Running UBA on Android / iOS

There are several options to run UBA on Android devices:

1) Native Mobile App.

* Pros: Easy to be installed via Play 

* Cons: Resources are bundled but not extensible.

* Read more at: https://github.com/eliranwong/UniqueBible/wiki/Android-iOS-Version.  

2) Hybrid Version

* Pros: Written as a cross-platform native app, designed to be extensible in terms of resources.

* Cons: Still in development, may be postponed indefinitely due to new development of Web Version [described below].

* Read more at: https://github.com/eliranwong/UniqueBibleAppHybrid

3) Web Browser Version

* Pros: Use the same resources and codes as the UBA desktop version.  Install on one device and access from any kinds of devices having a web browser.  For example, run a copy on an Android phone, and give everyone in the same room to use the app.

* Cons: Need a third-party app, e.g. Termux or iSH, to run UBA as a http-server.

The rest of this page describe how to set up UBA as a http-server on Android / iOS devices and run with a web browser.

# Running UBA http-server via Termux [Android] / iSH [iOS]

"Termux is an Android terminal emulator and Linux environment application that works directly with no rooting or setup required."  Read more about Termux at: https://wiki.termux.com/wiki/Main_Page

"iSH is a project to get a Linux shell environment running locally on your iOS device, using a usermode x86 emulator."  Read more at: https://ish.app/

With Termux or iSH, you can simply run UBA http-server on mobile devices.

Remarks: There are several other options on Android, we recommend Termux for its simplicity.

# Setup and startup on iOS / iPhone / iPad

https://github.com/eliranwong/UniqueBible/wiki/Running-UBA-server-on-iOS

# Setup on Android

1) Download "Termux" from standard Play Store.

2) Open "Termux" app after installed.

3) Run the following commands on your Termux app to get everything ready:

> pkg install root-repo

> pkg install python

> pkg install git

> git clone https://github.com/eliranwong/UniqueBible

# Startup of UBA http-server

Open Termux and run:

Remarks: It takes time for one-off automatic setup the first time UBA is launched.  UBA should start up much faster after the first run.

> cd UniqueBible

> python uba.py http-server & disown

(Note: We use "& disown" here so that the opened terminal session won't be prevented from new input.)

You should see:

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/telnet_setup.png">

