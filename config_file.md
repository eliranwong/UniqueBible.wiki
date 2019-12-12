# File "config.py"

This document describes items of configuration file "config.py".

You may change some of them according to your needs.

You can always restore to default settings, by:

1) close the app.
2) delete file "config.py"
3) open the app again and close properly.

# Version number

The first line is the version number.  It helps to check if a newer version is available.

<b>Do NOT change it!</b>

> config.version = 5.5

# Personal google api key

You can enter your personal google api key here.  It removes the water mark "... development ..." of google maps when you access "Exhaustive Library of Bible Locations".

> config.myGoogleApiKey = ""

# Options to use ibus as input method: True / False

This option may be useful on some Linux systems, where qt4 and qt5 applications use different input method variables.

> config.ibus = False

# Options to use built-in virtual keyboards: True / False

This option may be useful for touch-screen users who want to enter non-English characters for commands or notes.

> config.virtualKeyboard = False

# Specify the folder path of resources

Either a path relative to the UniqueBible folder or a full path is accepted.

> config.marvelData = "marvelData"

# Specify the number of tabs for bible reading and workspace

Remarks: More tabs may make slower the app to run.  Please use a reasonable number here.

> config.numberOfTab = 5

# Options to convert all bible book abbreviations to standard ones: YES / NO

> config.parserStandarisation = "NO"

# Options of language of book abbreviations: ENG / TC / SC

> config.standardAbbreviation = "ENG"

# Options to use landscape mode: True / False

> config.landscapeMode = True

# Options for NOT displaying any toolbars on startup: True / False

> config.noToolBar = False

# Options for displaying a single toolbar only: True / False

> config.singleToolBar = False

# Options to use large sets of icons: True / False

> config.toolBarIconFullSize = False

# Options on parallel mode: 0, 1, 2, 3

> config.parallelMode = 1

# Options to display the window showing instant information: 0, 1

> config.instantMode = 1

# Options to trigger instant information: True / False

> config.instantInformationEnabled = True

# Default font size of content in main window and workspace

> config.fontSize = 120

# Default font size of content in note editor

> config.noteEditorFontSize = 14

# Options to display bibles in formatted layout or paragraphs: True / False

# "False" here means displaying bible verse in plain format, with each one on a single line.

> config.readFormattedBibles = True

# Options to add sub-headings when "readFormattedBibles" is set to "False": True / False

> config.addTitleToPlainChapter = True

# Options to hide lexical entries or Strong's numbers: True / False

> config.hideLexicalEntryInBible = False

# Import setting - add a line break after each verse: True / False

> config.importAddVerseLinebreak = False

# Import setting - keep Strong's number for search: True / False

> config.importDoNotStripStrongNo = False

# Import setting - keep morphology codes for search: True / False

> config.importDoNotStripMorphCode = False

# Import setting - import text in right-to-left direction: True / False

> config.importRtlOT = False

# List of modules, which contains Hebrew / Greek texts

> config.originalTexts = ['original', 'MOB', 'MAB', 'MTB', 'MIB', 'MPB', 'OHGB', 'OHGBi', 'LXX', 'LXX1', 'LXX1i', 'LXX2', 'LXX2i']

# List of modules, which contains right-to-left texts on old testament

> config.rtlTexts = ["original", "MOB", "MAB", "MIB", "MPB", "OHGB", "OHGBi"]

# Open bible references on main window instead of workspace: Ture / False

> config.openBibleInMainViewOnly = False

# Last-opened bible version and passage to be displayed on main window

> config.mainText = "KJV"

> config.mainB = 1

> config.mainC = 1

> config.mainV = 1

# Last-opened bible version and passage to be displayed on workspace

> config.studyText = "NET"

> config.studyB = 43

> config.studyC = 3

> config.studyV = 16

# Additional version displayed in search results

# This version is displayed in parallel with the version being searched.

> config.iSearchVersion = "OHGB"

# Options to display multiple verses using both main text version and "iSearchVersion" in parallel format: True / False

> config.extractParallel = False

# Last-opened commentary text and passage

> config.commentaryText = "CBSC"

> config.commentaryB = 43

> config.commentaryC = 3

> config.commentaryV = 16

# Last-opened module for topical studies

> config.topic = "EXLBT"

# Last-opened dictionary module

> config.dictionary = "EAS"

# Last-opened encyclopedia module

> config.encyclopedia = "ISB"

# Last-opened book module

> config.book = "Timelines"

# Last string entered for searching book

> config.bookSearchString = ""

# Last string entered for searching note

> config.noteSearchString = ""

# Last-opened third-party dictionary

> config.thirdDictionary = "webster"

# Default Hebrew lexicon

> config.defaultLexiconStrongH = "TBESH"

# Default Greek lexicon

> config.defaultLexiconStrongG = "TBESG"

# Default lexicon based on ETCBC data

> config.defaultLexiconETCBC = "ConcordanceMorphology"

# Default lexicon on LXX words

> config.defaultLexiconLXX = "LXX"

# Default lexicon on GK entries

> config.defaultLexiconGK = "MCGED"

# Default lexicon on LN entries

> config.defaultLexiconLN = "LN"

# Maximum number of history records allowed to be stored

> config.historyRecordAllowed = 50

# Indexes of last-opened records

> config.currentRecord = {"main": 0, "study": 0}

# History records are kept in > config.history

> config.history = {"external": ["notes.uba"], "main": ["BIBLE:::KJV:::Genesis 1:1"], "study": ["BIBLE:::NET:::John 3:16"]}
