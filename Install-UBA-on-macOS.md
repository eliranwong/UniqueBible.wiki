# Install UBA on macOS

This wiki page describes how to install Unique Bible App on macOS.

The set up method given below are written for non-technical.  With this method, users do not require typing any command line entry, but it may takes a few more steps, when compared with methods running with command lines.  Technical users may also read command-line installation methods at https://github.com/eliranwong/UniqueBible/wiki/installation

Instructions below do not require command entry:

Step 1) Download and install Python Library

Step 2) Download the UBA zip package and Unzip

Step 3) Create a shortcut file

Step 4) Double-click the created shortcut file

# Step 1 - Download and install Python Library

Go to https://www.python.org/downloads/ to download official python installer:

<img width="1440" alt="py1" src="https://user-images.githubusercontent.com/25262722/172159326-c3512ce7-eb2c-4d6c-b2b6-67000aac2bcd.png">

Locate the downloaded file in the "Download" directory:

<img width="535" alt="py2" src="https://user-images.githubusercontent.com/25262722/172159343-b86e177a-61e9-4466-b666-647654cc6ce1.png">

Double-click to install Python Library

<img width="621" alt="py3" src="https://user-images.githubusercontent.com/25262722/172159345-0d77b5a4-f4a8-42e5-8f81-75bb719d0204.png">

# Step 2 - Download the UBA zip package

Click the link below and download:

[Unique Bible App zip package](https://github.com/eliranwong/UniqueBible/archive/refs/heads/main.zip)

Please note that it may take a while, do not close your web browser before the zip package is completely downloaded.

When the package is completely downloaded, you can find it unpacked in "Download" directory.

<img width="713" alt="ubazip1" src="https://user-images.githubusercontent.com/25262722/172160299-5f540b81-3687-4cd0-8870-2f6cfcb2e2e6.png">

You may want to move the UBA folder "UniqueBible-main" to where you want to store it, e.g. Desktop

<img width="1044" alt="ubazip2" src="https://user-images.githubusercontent.com/25262722/172160309-0696c40c-88e0-488c-a8aa-dc46dc60e529.png">

# Step 3 - Create a shortcut file

Inside the downloaded folder, locate file "uba.py" and right-click and select "Python Launcher" of the latest python version you installed in the step above.

<img width="755" alt="createShortcut1" src="https://user-images.githubusercontent.com/25262722/172205572-10b0b97f-a4b2-4c0a-8e8f-3a450f10f8fa.png">

At first, it does nothing, because you need to lift off security restriction before you can create a shortcut file with this method.

Open macOS "System Preferences", enter "security" to filter out available options.  Select "Security & Privacy".

<img width="842" alt="allowOpen0" src="https://user-images.githubusercontent.com/25262722/172205017-31edf365-6a87-459c-9c79-e54a4d23cc1f.png">

As you can see from the following screenshot, "uba.py" was blocked ...

Simply select "Open Anyway".

<img width="670" alt="allowOpen1" src="https://user-images.githubusercontent.com/25262722/172206872-1fb5cf04-a995-4e70-84a8-5d004eb7c362.png">

Then, select "Open"

<img width="670" alt="allowOpen2" src="https://user-images.githubusercontent.com/25262722/172205027-f27219ca-3555-4f6e-8fe1-580df4b65ef4.png">

Open the file "uba.py" again with "Python Launcher" of the latest python version you installed in step two.

<img width="755" alt="createShortcut1" src="https://user-images.githubusercontent.com/25262722/172205572-10b0b97f-a4b2-4c0a-8e8f-3a450f10f8fa.png">

After you see "Process completed", you should see a new file "uba.sh" is created in the same folder.

The "uba.sh" is the file, which we would use to run Unique Bible App on macOS.

<img width="1118" alt="createShortcut2" src="https://user-images.githubusercontent.com/25262722/172205587-89852d67-1832-484a-86c2-c6e8419003fb.png">

# Step 4 - Launch Unique Bible App

Right click the file "uba.sh" (NOT "uba.py") and select "Open With" > "Other"

<img width="667" alt="runShortcut1" src="https://user-images.githubusercontent.com/25262722/172212924-d69ed76f-078d-4ae9-bd47-08fa40d05171.png">

Select directory "Applications" and double-click to open "Utilities".

<img width="805" alt="runShortcut2" src="https://user-images.githubusercontent.com/25262722/172212934-616854be-4162-460e-9fe0-e75e49cdb27a.png">

Change "Recommended Applications" to "All Applications".

Select "Terminal".

Select "Always Open With"

Select "Open"

<img width="803" alt="runShortcut3" src="https://user-images.githubusercontent.com/25262722/172212937-ce455852-c55c-41d6-9334-857c59bc36e9.png">

In the first run, Unique Bible App automatically install all required and featured packages for users.  Therefore, the first run takes more time than a regular setup.

<img width="510" alt="finish0" src="https://user-images.githubusercontent.com/25262722/172212942-e5398156-2055-4cdd-b6db-06bed15ffd30.png">

Select "OK" to update required files.

<img width="1440" alt="finish1" src="https://user-images.githubusercontent.com/25262722/172214699-d95fe1c4-5e9d-4710-803d-e70d7783eff9.png">

Congratulations!  With steps above, you should finally see Unique Bible App loaded with bible content.

<img width="1440" alt="finish2" src="https://user-images.githubusercontent.com/25262722/172212953-b6401fa5-1583-4a10-b2b2-3c5ea5a325fa.png">

# Run Unique Bible App after initial Setup

The steps above are required to be done once.

To launch UBA thereafter, simply double-click the shortcut file "uba.sh". 

# Executable App Shortcut

Instead of running UBA with uba.sh, you can create an executable app shortcut.  

Read https://github.com/eliranwong/UniqueBible/wiki/Create-an-Executable-Shortcut-on-macOS
