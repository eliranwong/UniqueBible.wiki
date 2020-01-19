# Use Google Translate on UniqueBible

You can use Google Translate to translate text displayed on UniqueBible.

# Install 'googletrans' First

To use integrated features of Google Translate, you need to install a python package called 'googletrans'.  Run in terminal:

> pip3 install googletrans

# Step 1 - Configure your Language

From menu bar, select "Configure my Language".

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_1a.png">

Select your favourite language from the dialog box.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/translate_interface_1b.png">

# Step 2 - Select Text and Translate

Select the text you want to translate.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/google_translate2.png">

Translation comes up with a dialog box.  Translated text is automatically copied to the clipboard on your device.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/google_translate3.png">

# Use command keyword "TRANSLATE"

Feature - Use google translate to entered text<br>
Usage - TRANSLATE:::[language code]:::[text to be translated]<br>
Language code of config.userLanguage is used by default if language code is not provided.  If config.userLanguage is not defined, "en" is used.<br>
Users may check supported language codes in file Languages.py<br>

e.g. TRANSLATE:::測試<br>
e.g. TRANSLATE:::en:::測試<br>
e.g. TRANSLATE:::zh-CN:::test<br>
e.g. TRANSLATE:::ja:::test<br>
