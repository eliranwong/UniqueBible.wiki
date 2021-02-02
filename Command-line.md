UniqueBible.app supports a set of command lines for quick navigation to bible passages or tools.

![screenshot_command_line](https://github.com/eliranwong/UniqueBible/blob/master/screenshots/screenshot_command_line.png)

Users can run our built-in commands with command field as indicated above.

# General Remarks:

These remarks apply to all supported commands described below.

1) You can press "TAB" as a shortcut to make command line field in focus and ready for typing.
2) Use of command KEYWORD is case-insensitive.  For example, "compare:::John 3:16" produces the same result as "COMPARE:::John 3:16".
3) Where bible reference is part of a command, common book abbreviations are supported.  For example, the following references are all accepted:<br>
"John 3:16", "Jn 3:16", "Joh 3:16".
4) Keywords starting with "_" are generally internal commands created for GUI operations.  They are not kept as part of history records.

# [KEYWORD] BIBLE
<b>Feature - </b>Open a bible chapter or multiples verses on main or study view.<br>
<b>Usage - </b>BIBLE:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) The bible version last opened on main view is opened by default if "[BIBLE_VERSION]:::" or "BIBLE:::[BIBLE_VERSION]:::" is omitted.<br>
2) If "BIBLE:::" command is called from manual entry via command field or a link within the content on main view, bible text is opened on main view.<br>
3) If "BIBLE:::" command is called from a link within the content on study view and "Bible Display on Study View" is enabled, bible text is opened on study view.<br>
4) If "BIBLE:::" command is called from a link within the content on study view and "Bible Display on Study View" is disabled, bible text is opened on main view.<br>
5) Common abbreviations of bible references are supported.<br>
<br>
<b>e.g. </b>John 3:16<br>
<b>e.g. </b>Jn 3:16; Rm 5:8; Deu 6:4<br>
<b>e.g. </b>BIBLE:::John 3:16<br>
<b>e.g. </b>BIBLE:::Jn 3:16; Rm 5:8; Deu 6:4<br>
<b>e.g. </b>BIBLE:::KJV:::John 3:16<br>
<b>e.g. </b>BIBLE:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4<br>

# [KEYWORD] MAIN
<b>Feature - </b>Open a bible chapter or multiples verses on main view.<br>
<b>Usage - </b>MAIN:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) The bible version last opened on main view is opened by default if "[BIBLE_VERSION]:::" or "MAIN:::[BIBLE_VERSION]:::" is omitted.<br>
2) Common abbreviations of bible references are supported.<br>
<br>
<b>e.g. </b>John 3:16<br>
<b>e.g. </b>Jn 3:16; Rm 5:8; Deu 6:4<br>
<b>e.g. </b>MAIN:::John 3:16<br>
<b>e.g. </b>MAIN:::Jn 3:16; Rm 5:8; Deu 6:4<br>
<b>e.g. </b>MAIN:::KJV:::John 3:16<br>
<b>e.g. </b>MAIN:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4<br>

# [KEYWORD] STUDY
<b>Feature - </b>Open a bible chapter or multiples verses on study / main view.<br>
<b>Usage - </b>STUDY:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) The bible version last opened on study view is opened by default if "[BIBLE_VERSION]:::" is omitted.<br>
2) If "Bible Display on Study View" is enabled, bible text is opened on study view.<br>
3) If "Bible Display on Study View" is disabled, bible text is opened on main view.<br>
4) Common abbreviations of bible references are supported.<br>
<br>
<b>e.g. </b>STUDY:::John 3:16<br>
<b>e.g. </b>STUDY:::Jn 3:16; Rm 5:8; Deu 6:4<br>
<b>e.g. </b>STUDY:::KJV:::John 3:16<br>
<b>e.g. </b>STUDY:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4<br>

# [KEYWORD] TEXT
<b>Feature - </b>Change the bible version of the last opened passage on main view.<br>
<b>Usage - </b>TEXT:::[BIBLE_VERSION]<br>
<br>
<b>e.g. </b>TEXT:::KJV<br>
<b>e.g. </b>TEXT:::NET<br>

# [KEYWORD] COMPARE
<b>Feature - </b>Compare bible versions of a single or multiple references.<br>
<b>Usage - </b>COMPARE:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) All installed bible versions are opened for comparison if "[BIBLE_VERSION(S)]:::" is omitted.<br>
2) Multiple bible versions for comparison are separated by "_".<br>
3) If a single reference is entered and bible versions for comparison are specified, verses of the same chapter of the entered reference are opened.<br>
4) Muliple verse references are supported for comparison.<br>
<br>
<b>e.g. </b>COMPARE:::John 3:16<br>
<b>e.g. </b>COMPARE:::KJV_NET_CUV:::John 3:16<br>
<b>e.g. </b>COMPARE:::KJV_NET_CUV:::John 3:16; Rm 5:8<br>

# [KEYWORD] DIFF
<b>Feature - </b>Compare bible versions against the last opened version, with highlights of differences.<br>
<b>Dependency - </b>This feature is available since the release of version 5.7.  You have to install package 'diff_match_patch' to run this feature.  Read https://github.com/eliranwong/UniqueBible#install-dependencies for guideline on installation.<br>
<b>Usage - </b>DIFF:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) Last-opened bible version is always displayed at the top for comparison.<br>
2) All installed bible versions are opened for comparison if "[BIBLE_VERSION(S)]:::" is omitted.<br>
3) Multiple bible versions for comparison are separated by "_".<br>
4) Muliple verse references are supported for comparison.<br>
<br>
<b>e.g. </b>DIFF:::Joh 3:16<br>
<b>e.g. </b>DIFF:::KJV_ASV_WEB:::Joh 3:16; Rm 5:8

# [KEYWORD] DIFFERENCE
<b>Feature - </b>same as [KEYWORD] DIFF<br>
<b>Usage - </b>DIFFERENCE:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE(S)]<br>
<br>
<b>e.g. </b>DIFFERENCE:::Joh 3:16<br>
<b>e.g. </b>DIFFERENCE:::KJV_ASV_WEB:::Joh 3:16; Rm 5:8

# [KEYWORD] PARALLEL
<b>Feature - </b>Display bible versions of the same chapter in parallel columns.<br>
<b>Usage - </b>PARALLEL:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE]<br>
<b>Remarks:</b><br>
1) Multiple bible versions for comparison are separated by "_".<br>
2) If a single reference is entered and bible versions for comparison are specified, verses of the same chapter of the entered reference are opened.<br>
3) Muliple verse references are supported for comparison.<br>
4) Only the bible version last opened on main view is opened if "[BIBLE_VERSION(S)]:::" is omitted.<br>
<br>
<b>e.g. </b>PARALLEL:::NIV_CCB_CEB:::John 3:16<br>
<b>e.g. </b>PARALLEL:::NIV_CCB_CEB:::John 3:16; Rm 5:8<br>

# [KEYWORD] PASSAGES
<b>Feature - </b>Display different bible passages of the same bible version in parallel columns.  It is created for studying similar passages.<br>
<b>Usage - </b>PASSAGES:::[BIBLE_VERSION]:::[BIBLE_REFERENCE]<br>
<b>Remarks:</b><br>
1) Only the bible version last opened on main view is opened if "[BIBLE_VERSION(S)]:::" is omitted.<br>
2) Only the first bible version specified in the command is taken, even multiple bible versions are entered and separated by "_".<br>
3) Users can read an additional version by setting config.extractParallel as True.<br>
4) Book abbreviations and ranges of verses are supported for bible references.<br>
5) If a chapter reference is entered, only verse 1 of the chapter specified is displayed.<br>
<br>
<b>e.g. </b>PASSAGES:::Mat 3:13-17; Mark 1:9-11; Luk 3:21-23<br>
<b>e.g. </b>PASSAGES:::KJV:::Mat 3:13-17; Mark 1:9-11; Luk 3:21-23<br>

# [KEYWORD] SEARCH
<b>e.g. </b>SEARCH:::KJV:::love<br>
<b>e.g. </b>SEARCH:::KJV_WEB:::love<br>

# [KEYWORD] SHOWSEARCH
<b>e.g. </b>SHOWSEARCH:::KJV:::love<br>

# [KEYWORD] ADVANCEDSEARCH
<b>e.g. </b>ADVANCEDSEARCH:::KJV:::Book = 1 AND Scripture LIKE '%love%'<br>

# [KEYWORD] ANDSEARCH
<b>e.g. </b>ANDSEARCH:::KJV:::love|Jesus<br>
alias of, <b>e.g. </b>ADVANCEDSEARCH:::KJV:::Scripture LIKE "%love%" AND Scripture LIKE "%Jesus%"<br>

# [KEYWORD] ORSEARCH
<b>e.g. </b>ORSEARCH:::KJV:::love|Jesus<br>
alias of, <b>e.g. </b>ADVANCEDSEARCH:::KJV:::Scripture LIKE "%love%" OR Scripture LIKE "%Jesus%"<br>

# [KEYWORD] INDEX
<b>e.g. </b>INDEX:::Gen 1:1<br>

# [KEYWORD] CROSSREFERENCE
<b>e.g. </b>CROSSREFERENCE:::Gen 1:1<br>

# [KEYWORD] TSKE
<b>e.g. </b>TSKE:::Gen 1:1<br>

# [KEYWORD] COMMENTARY
<b>Feature - </b>Open commentary of a bible reference.<br>
<b>Usage - </b>COMMENTARY:::[COMMENTARY_MODULE]:::[BIBLE_REFERENCE]<br>
<b>Remarks:</b><br>
1) The last opened commentary module is opened if "[COMMENTARY_MODULE]:::" is omitted.<br>
2) Commentary is opened on study view.<br>
<br>
<b>e.g. </b>COMMENTARY:::John 3:16<br>
<b>e.g. </b>COMMENTARY:::CBSC:::John 3:16<br>

# [KEYWORD] COMMENTARY2
<b>Feature - </b>Open commentary of a bible reference.<br>
<b>Usage - </b>COMMENTARY2:::[COMMENTARY_MODULE]:::[BIBLE_REFERENCE]<br>
<b>Remarks:</b><br>
1) The last opened commentary module is opened if "[COMMENTARY_MODULE]:::" is omitted.<br>
2) Commentary is opened on study view.<br>
3) Bible reference used with "COMMENTARY2:::" is formatted as [BOOK_NUMBER.CHAPTER_NUMBER.VERSE_NUMBER], see examples below.<br>
<br>
<b>e.g. </b>COMMENTARY2:::43.3.16<br>
<b>e.g. </b>COMMENTARY2:::CBSC:::43.3.16<br>

# [KEYWORD] COMBO
<b>e.g. </b>COMBO:::Gen 1:1<br>

# [KEYWORD] TRANSLATION
<b>e.g. </b>TRANSLATION:::Gen 1:1<br>

# [KEYWORD] DISCOURSE
<b>e.g. </b>DISCOURSE:::Gen 1:1<br>

# [KEYWORD] WORDS
<b>e.g. </b>WORDS:::Gen 1:1<br>

# [KEYWORD] LEXICON
<b>e.g. </b>LEXICON:::BDB:::H7225<br>

# [KEYWORD] LMCOMBO
<b>e.g. </b>LMCOMBO:::E70002:::ETCBC:::subs.f.sg.a<br>

# [KEYWORD] LEMMA
<b>e.g. </b>LEMMA:::E70002<br>
<b>e.g. </b>LEMMA:::H7225<br>

# [KEYWORD] MORPHOLOGYCODE
<b>e.g. </b>MORPHOLOGYCODE:::E70002,subs.f.sg.a<br>

# [KEYWORD] MORPHOLOGY
<b>e.g. </b>MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND Morphology LIKE '%feminine%'<br>

# [KEYWORD] SEARCHMORPHOLOGY
<b>e.g. </b>SEARCHMORPHOLOGY:::E70002:::feminine<br>
alias of <b>e.g. </b>MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND (Morphology LIKE "%feminine%")<br>
<b>e.g. </b>SEARCHMORPHOLOGY:::E70002:::feminine|noun<br>
alias of <b>e.g. </b>MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND (Morphology LIKE "%feminine%" OR Morphology LIKE "%noun%")<br>

# [KEYWORD] WORD
<b>e.g. </b>WORD:::1:::2<br>

# [KEYWORD] CLAUSE
<b>e.g. </b>Embed in the first clause of Gen 1:1 in MAB<br>
<b>e.g. </b>CLAUSE:::1.1.1:::1<br>

# [KEYWORD] SEARCHTOOL
<b>e.g. </b>SEARCHTOOL:::EXLBP:::Jesus<br>
<b>e.g. </b>SEARCHTOOL:::HBN:::Jesus<br>
<b>e.g. </b>SEARCHTOOL:::EXLBL:::Jerusalem<br>
<b>e.g. </b>SEARCHTOOL:::EXLBT:::faith<br>
<b>e.g. </b>SEARCHTOOL:::EAS:::faith<br>
<b>e.g. </b>SEARCHTOOL:::ISB:::faith<br>
<b>e.g. </b>SEARCHTOOL:::mETCBC:::prep<br>

# [KEYWORD] EXLB
<b>e.g. </b>EXLB:::exlbp:::BP904<br>
<b>e.g. </b>EXLB:::exlbl:::BL636<br>

# [KEYWORD] DICTIONARY
<b>e.g. </b>DICTIONARY:::EAS1312<br>

# [KEYWORD] ENCYCLOPEDIA
<b>e.g. </b>ENCYCLOPEDIA:::ISB:::ISBE3333<br>

# [KEYWORD] SEARCHTHIRDDICTIONARY
<b>e.g. </b>SEARCHTHIRDDICTIONARY:::faith<br>

# [KEYWORD] THIRDDICTIONARY
<b>e.g. </b>THIRDDICTIONARY:::webster:::FAITH<br>

# [KEYWORD] BOOK
<b>e.g. </b>BOOK:::Timelines:::2210-2090_BCE<br>

# [KEYWORD] SEARCHBOOK
To search the last opened book module<br>
<b>e.g. </b>SEARCHBOOK:::Abraham<br>
To search a particular book module<br>
<b>e.g. </b>SEARCHBOOK:::OT_History1:::Abraham<br>
To search mutliple books, separate book modules with a comma ",".<br>
<b>e.g. </b>SEARCHBOOK:::OT_History1,OT_History2:::Abraham<br>
To search all installed book modules:<br>
<b>e.g. </b>SEARCHBOOK:::ALL:::Abraham<br>
<i>Remarks: </i>Module creator should avoid comma for naming a book module.<br>

# [KEYWORD] SEARCHCHAPTERNOTE
<b>e.g. </b>SEARCHCHAPTERNOTE:::faith<br>

# [KEYWORD] SEARCHVERSENOTE
<b>e.g. </b>SEARCHVERSENOTE:::faith<br>

# [KEYWORD] CMD
Feature - Run an os command<br>
Warning! Make sure you know what you are running before you use this keyword.  The running command may affect data outside UniqueBible folder.  Use at your own risk!

Examples on Windows:<br>
<b>e.g. </b>cmd:::notepad<br>
<b>e.g. </b>cmd:::start latest_changes.txt

Examples on macOS:<br>
<b>e.g. </b>cmd:::open latest_changes.txt<br>
<b>e.g. </b>cmd:::open "~/Applications/Visual Studio Code.app"/

Examples on Linux:<br>
<b>e.g. </b>cmd:::firefox<br>
<b>e.g. </b>cmd:::mkdir -p myNotes; cd myNotes; gedit test.txt<br>
<b>e.g. </b>cmd:::rm -rf myNotes<br>
<b>e.g. </b>cmd:::google-chrome https://uniquebible.app

# [KEYWORD] SPEAK
<b>Usage - </b>SPEAK:::[TEXT]<br>
<b>Usage - </b>SPEAK:::[LANGUAGE]:::[TEXT]<br>
Feature: run text-to-speech function<br>
If language is not specified, config.ttsDefaultLanguage is applied.

<b>e.g. </b>SPEAK:::All Scripture is inspired by God<br>
<b>e.g. </b>SPEAK:::en-gb:::All Scripture is inspired by God<br>
<b>e.g. </b>SPEAK:::zh-cn:::聖經都是上帝所默示的<br>
<b>e.g. </b>SPEAK:::zh-tw:::聖經都是上帝所默示的

# [KEYWORD] MP3
Feature: run youtube-dl to download mp3 from youtube, provided that youtube-dl is installed on user's system<br>
Usage - MP3:::[youtube_link]<br>

# [KEYWORD] MP4
Usage - MP4:::[youtube_link]<br>

# [KEYWORD] _open
open a file inside marvelData folder<br>
e.g. _open:::.<br>
e.g. _open:::bibles<br>

# [KEYWORD] open
e.g. open:::.<br>

# [KEYWORD] TRANSLATE
Feature - Use google translate to entered text<br>
Usage - TRANSLATE:::[language code]:::[text to be translated]<br>
Language code of config.userLanguage is used by default if language code is not provided.  If config.userLanguage is not defined, "en" is used.<br>
Users may check supported language codes in file Languages.py<br>
e.g. TRANSLATE:::測試<br>
e.g. TRANSLATE:::en:::測試<br>
e.g. TRANSLATE:::zh-CN:::test<br>
e.g. TRANSLATE:::ja:::test<br>

# [KEYWORD] _imv
<b>e.g. </b>_imv:::1.1.1<br>
<b>e.g. </b>_imv:::43.3.16

# [KEYWORD] _instantverse
<b>e.g. </b>_instantVerse:::KJV:::1.1.1

# [KEYWORD] _instantword
<b>e.g. </b>_instantWord:::1:::h2

# [KEYWORD] _menu
<b>e.g. </b>_menu:::

# [KEYWORD] _commentary
<b>e.g. </b>_commentary:::CBSC.1.1.1

# [KEYWORD] _book
<b>e.g. </b>_book:::

# [KEYWORD] _info
<b>e.g. </b>_info:::Genesis

# [KEYWORD] _bibleinfo
<b>e.g. </b>_bibleinfo:::KJV

# [KEYWORD] _commentaryinfo
<b>e.g. </b>_commentaryinfo:::CBSC

# [KEYWORD] _command
<b>e.g. </b>_command:::testing

# [KEYWORD] _history
<b>e.g. </b>_history:::main
<b>e.g. </b>_history:::study

# [KEYWORD] _historyrecord
<b>e.g. </b>_historyrecord:::1

# [KEYWORD] _image
<b>e.g. </b>_image:::EXLBL:::1.jpg

# [KEYWORD] _editchapternote
<b>e.g. </b>_editchapternote:::

# [KEYWORD] _editversenote
<b>e.g. </b>_editversenote:::

# [KEYWORD] _openchapternote
<b>e.g. </b>_openchapternote:::43.3

# [KEYWORD] _openversenote
<b>e.g. </b>_openversenote:::43.3.16

# [KEYWORD] _openfile
<b>e.g. </b>_openfile:::1

# [KEYWORD] _editfile
<b>e.g. </b>_editfile:::1

# [KEYWORD] _website
<b>e.g. </b>_website:::https://marvel.bible

# [KEYWORD] _uba
<b>e.g. </b>_uba:::file://notes.uba<br>
<b>e.g. </b>_uba:::file://note_editor_key_combo.uba

# [KEYWORD] _biblenote
<b>e.g. </b>_biblenote:::1.1.1.[1]

# [KEYWORD] _wordnote
<b>e.g. </b>_wordnote:::LXX1:::l1

# [KEYWORD] _searchword
<b>e.g. </b>_searchword:::1:::1

# [KEYWORD] _paste
<b>e.g. </b>_paste:::
