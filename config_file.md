# File "config.py"

"config.py" is a plain text file, containing configuration settings of UniqueBible.app.  This file is generated when the app is launched in the first time.

This document describes items of configuration file "config.py".  You may change some of them according to your needs, with a text editor.

You can always restore to all default settings, by:

1) close the app.
2) delete file "config.py"
3) open the app again and close properly.

# Version number

The first line is the version number.  It helps to check if a newer version is available.

<b>Do NOT change it!</b>

> version = 7.3

# Personal google api key

You can enter your personal google api key here.  It removes the water mark "... development ..." of google maps when you access "Exhaustive Library of Bible Locations".

> myGoogleApiKey = ""

# Options to use remote control: True / False

This feature is created for use in church settings.  If True, users can use an additional command field, in an additional window, to control the content being displayed, even the main window of UniqueBible.app is displayed on extended screen.

> remoteControl = False

# Options to use ibus as input method: True / False

This option may be useful on some Linux systems, where qt4 and qt5 applications use different input method variables.

> ibus = False

# Options to use built-in virtual keyboards: True / False

This option may be useful for touch-screen users who want to enter non-English characters for commands or notes.

> virtualKeyboard = False

# Specify the folder path of resources

Either a path relative to the UniqueBible folder or a full path is accepted.

> marvelData = "marvelData"

# Specify the number of tabs for bible reading and workspace

Remarks: More tabs may make slower the app to run.  Please use a reasonable number here.

> numberOfTab = 5

# Options to convert all bible book abbreviations to standard ones: YES / NO

> parserStandarisation = "NO"

# Options of language of book abbreviations: ENG / TC / SC

> standardAbbreviation = "ENG"

# Options to use landscape mode: True / False

> landscapeMode = True

# Options for NOT displaying any toolbars on startup: True / False

> noToolBar = False

# Options for displaying a single toolbar only: True / False

> singleToolBar = False

# Options to use large sets of icons: True / False

> toolBarIconFullSize = False

# Options on parallel mode: 0, 1, 2, 3

> parallelMode = 1

# Options to display the window showing instant information: 0, 1

> instantMode = 1

# Options to trigger instant information: True / False

> instantInformationEnabled = True

# Default font

> font = ''

You may change the default font here to your favourite font installed on your system, e.g. 

> font = 'Calibri'

# Default font size of content in main window and workspace

> fontSize = 120

# Default font size of content in note editor

> noteEditorFontSize = 14

# Options to display bibles in formatted layout or paragraphs: True / False

# "False" here means displaying bible verse in plain format, with each one on a single line.

> readFormattedBibles = True

# Options to add sub-headings when "readFormattedBibles" is set to "False": True / False

> addTitleToPlainChapter = True

# Options to hide lexical entries or Strong's numbers: True / False

> hideLexicalEntryInBible = False

# Import setting - add a line break after each verse: True / False

> importAddVerseLinebreak = False

# Import setting - keep Strong's number for search: True / False

> importDoNotStripStrongNo = False

# Import setting - keep morphology codes for search: True / False

> importDoNotStripMorphCode = False

# Import setting - import text in right-to-left direction: True / False

> importRtlOT = False

# List of modules, which contains Hebrew / Greek texts

> originalTexts = ['original', 'MOB', 'MAB', 'MTB', 'MIB', 'MPB', 'OHGB', 'OHGBi', 'LXX', 'LXX1', 'LXX1i', 'LXX2', 'LXX2i']

# List of modules, which contains right-to-left texts on old testament

> rtlTexts = ["original", "MOB", "MAB", "MIB", "MPB", "OHGB", "OHGBi"]

# Open bible references on main window instead of workspace: Ture / False

> openBibleInMainViewOnly = False

# Last-opened bible version and passage to be displayed on main window

> mainText = "KJV"

> mainB = 1

> mainC = 1

> mainV = 1

# Last-opened bible version and passage to be displayed on workspace

> studyText = "NET"

> studyB = 43

> studyC = 3

> studyV = 16

# Additional version displayed in search results

# This version is displayed in parallel with the version being searched.

> iSearchVersion = "OHGB"

# Options to display multiple verses using both main text version and "iSearchVersion" in parallel format: True / False

> extractParallel = False

# Last-opened commentary text and passage

> commentaryText = "CBSC"

> commentaryB = 43

> commentaryC = 3

> commentaryV = 16

# Last-opened module for topical studies

> topic = "EXLBT"

# Last-opened dictionary module

> dictionary = "EAS"

# Last-opened encyclopedia module

> encyclopedia = "ISB"

# Last-opened book module

> book = "Timelines"

# Last string entered for searching book

> bookSearchString = ""

# Last string entered for searching note

> noteSearchString = ""

# Last-opened third-party dictionary

> thirdDictionary = "webster"

# Default Hebrew lexicon

> defaultLexiconStrongH = "TBESH"

# Default Greek lexicon

> defaultLexiconStrongG = "TBESG"

# Default lexicon based on ETCBC data

> defaultLexiconETCBC = "ConcordanceMorphology"

# Default lexicon on LXX words

> defaultLexiconLXX = "LXX"

# Default lexicon on GK entries

> defaultLexiconGK = "MCGED"

# Default lexicon on LN entries

> defaultLexiconLN = "LN"

# Maximum number of history records allowed to be stored

> historyRecordAllowed = 50

# Indexes of last-opened records

> currentRecord = {"main": 0, "study": 0}

# History records are kept in > history

> history = {"external": ["notes.uba"], "main": ["BIBLE:::KJV:::Genesis 1:1"], "study": ["BIBLE:::NET:::John 3:16"]}

# History records of installing modules

<b>Do NOT change it!  This entry is used for checking availability of new versions.</b>