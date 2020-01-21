# Translate Program Interface into Your Languages

From version 9.5 onwards, UniqueBible.app supports translation of program interface into a language of your own choice.  We use intergrated Google Translate.  Therefore, we supports translation of interface into 104 languages as Google Translate supports.

# Install 'googletrans' First

To translate the program interface.  You need to install a python package called 'googletrans'.  Run in terminal:

> pip3 install googletrans

# Step 1 - Configure your Language

From menu bar, select "Configure my Language".

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_1a.png">

Select your favourite language from the dialog box.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_1b.png">

# Step 2 - Translate

From menu bar, select "Translate Program Interface my Language".

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_2.png">

# Step 3 - Restart

A dialog box comes up when the translation is finished.  You then need a restart of the application to apply the changes.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_3.png">

# Step 4 - Toogle between Default English and your Language

You can easlity toogle the translation between the default English one and your language.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_4.png">

# [OPTIONAL] Customise  / Improve Interface Translation

You can use a text editor to edit the values of dictionary "translation" located in file "config.py", to improve or shape the translation as you like.

<b>Remarks: Do not edit file "config.py" when the application is running.  Close the application first before you edit the file.</b>

<b>AFTER</b> editing and saving file "config.py", open the app again to view the changes.

In the following example, we edited the value of "menu1_setChineseFont":

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_customise.png">

# How to add new interface items available after translation feature is run?

Don't worry.  New items, if available, will be automatically translated and added when the application starts.
