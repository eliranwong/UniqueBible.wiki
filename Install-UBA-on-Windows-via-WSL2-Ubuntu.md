# Install Unique Bible App on Windows

On Windows, there are two major ways you can run Unique Bible App (UBA) desktop version:

1) Setup python library on Windows and run UBA.  For this option, read https://github.com/eliranwong/UniqueBible/wiki/Install-on-Windows

2) Install UBA via Windows Subsystem for Linux (version 2)

We think the second option is better as UBA run faster, more reliable and more flexible.  Some UBA features may work only with second option but not with the first.  We are going to briefly describe how to install UBA on Windows via WSL2 on this wiki page.

# What is WSL

The Windows Subsystem for Linux lets developers run a GNU/Linux environment -- including most command-line tools, utilities, and applications -- directly on Windows, unmodified, without the overhead of a traditional virtual machine or dualboot setup.

The default version of the latest WSL is version 2, which supports running our Unique Bible App desktop version.

Read more at: https://learn.microsoft.com/en-us/windows/wsl/about

# Prerequisites

You must be running Windows 10 version 2004 and higher (Build 19041 and higher) or Windows 11 to use the commands below.

Read more at https://learn.microsoft.com/en-us/windows/wsl/install

# Install Ubuntu on Windows via WSL

Open PowerShell or Windows Command Prompt in administrator mode by right-clicking and selecting "Run as administrator", enter the wsl --install command, then restart your machine.

1) Right-click Windows icon, select Terminal (Admin)

2) Run:

> wsl --install

3) Re-start Windows when it finish.

<img width="600" alt="adminPowerShell" src="https://user-images.githubusercontent.com/25262722/221000635-c1299ed4-85d3-4646-a1ff-b8c9d354a340.png">

# Setup Newly Installed Ubuntu

After Windows is restarted, enter your username and password the first time you run Ubuntu via WSL2

<img width="753" alt="wslsetup" src="https://user-images.githubusercontent.com/25262722/220993816-b6fecded-da83-4c04-bd49-1cb28ce4fc82.png">

# Install basic library and tools

Run in WSL terminal:

> sudo apt update && sudo apt -y dist-upgrade

(Remarks: Password entry is required once when you first use "sudo" in a single session.)

> sudo apt -y install software-properties-common dirmngr apt-transport-https lsb-release ca-certificates apt-utils build-essential make cmake tree wget curl git zip unzip xz-utils nano micro w3m lynx sqlite3 libsqlite3-dev sqlitebrowser libnss3 libnss3-dev libgl1-mesa-dev mesa-utils libglu1-mesa lsb-release binutils ffmpeg gawk opencc plocate gnome-keyring libssl-dev libffi-dev libpci3 libpci-dev python3 python3-setuptools python3-pip python3-dev python3-venv zlib1g-dev libgdbm-dev libreadline-dev libbz2-dev gcc xorg-dev exo-utils dex xdg-utils libavcodec-extra libportaudio2 moreutils llvm tk-dev liblzma-dev python3-openssl libxml2-dev libxmlsec1-dev protobuf-compiler libc6-dev libstdc++-12-dev libxcb-cursor-dev libxcb-cursor0 libncurses-dev libncurses6 ubuntu-restricted-addons ubuntu-restricted-extras gstreamer1.0-plugins-base gstreamer1.0-plugins-good gstreamer1.0-plugins-bad gstreamer1.0-plugins-ugly xsel portaudio19-dev vlc python3-wheel python3-wheel-whl twine

# Install UBA

Run in WSL terminal:

```
cd
mkdir -p UniqueBible
cd Uniquebible
python3 -m venv venv
source venv/bin/activate
pip install --upgrade uniquebible
echo "alias uniquebible='"$(which uniquebible)"'" >> ~/.bashrc
```

# Run UBA

> uniquebible

(Remarks: It takes time for initial setup the first time when you will run UBA.)

<img width="960" alt="firstrun" src="https://user-images.githubusercontent.com/25262722/221002289-2908e877-0740-413c-b59e-b4463d4135c9.png">

# Note - Extra steps if you use "PyQt5" on Ubuntu [optional]

UBA supports Qt library PySide6, PySide2 and PyQt5.  If you prefer using PyQt5 on Ubuntu, follow the steps below:

1. Quit UBA first

2. Install PyQt5 packages on Ubuntu, run:

> sudo apt install python3-pyqt5 python3-pyqt5.sip python3-pyqt5.qtmultimedia python3-pyqt5.qtwebengine python3-pyqt5.qtwebchannel

3. Edit file "config.py", located in UBA home directory:

> qtLibrary = 'pyqt5'

4. Remove existing venv* directories, by running

> cd UniqueBible

> rm -rf venv*

5. Create an empty file "use_system_site_packages" in UniqueBible home directory, by running:

> cd UniqueBible

> touch use_system_site_packages

6. Run UBA again:

> python3 uba.py

# Note - How to Run Ubuntu Terminal

You can launch Ubuntu terminal directly from taskbar
<img width="436" alt="runWSLfromTaskbar" src="https://user-images.githubusercontent.com/25262722/221001427-9352fc17-6c63-4c6d-8851-5110e41805b9.png">

Alternately, you can select Ubuntu after you launch Windows Powershell

<img width="551" alt="runfrompowershell" src="https://user-images.githubusercontent.com/25262722/221001459-fb5902f6-3f5f-4292-9c65-e5558024cb87.png">

You may also set WSL Ubuntu as the default terminal in Windows Powershell settings