# [KEYWORD] BIBLE
Feature - Open a bible chapter or multiples verses on main or study view.
Usage - BIBLE:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]
Remarks:
1) The bible version currently active on main view is opened by default if "[BIBLE_VERSION]:::" or "BIBLE:::[BIBLE_VERSION]:::" is omitted.
2) If "BIBLE:::" command is called from manual entry via command field or a link within the content on main view, bible text is opened on main view.
3) If "BIBLE:::" command is called from a link within the content on study view and "Bible Display on Study View" is enabled, bible text is opened on study view.
4) If "BIBLE:::" command is called from a link within the content on study view and "Bible Display on Study View" is disabled, bible text is opened on main view.
5) Common abbreviations of bible references are supported.
Examples:
e.g. John 3:16
e.g. Jn 3:16; Rm 5:8; Deu 6:4
e.g. BIBLE:::John 3:16
e.g. BIBLE:::Jn 3:16; Rm 5:8; Deu 6:4
e.g. BIBLE:::KJV:::John 3:16
e.g. BIBLE:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4
# [KEYWORD] MAIN
Feature - Open a bible chapter or multiples verses on main view.
Usage - MAIN:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]
Remarks:
1) The bible version currently active on main view is opened by default if "[BIBLE_VERSION]:::" or "MAIN:::[BIBLE_VERSION]:::" is omitted.
2) Common abbreviations of bible references are supported.
Examples:
e.g. John 3:16
e.g. Jn 3:16; Rm 5:8; Deu 6:4
e.g. MAIN:::John 3:16
e.g. MAIN:::Jn 3:16; Rm 5:8; Deu 6:4
e.g. MAIN:::KJV:::John 3:16
e.g. MAIN:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4
# [KEYWORD] STUDY
Feature - Open a bible chapter or multiples verses on study / main view.
Usage - STUDY:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]
Remarks:
1) The bible version currently active on study view is opened by default if "[BIBLE_VERSION]:::" is omitted.
2) If "Bible Display on Study View" is enabled, bible text is opened on study view.
3) If "Bible Display on Study View" is disabled, bible text is opened on main view.
4) Common abbreviations of bible references are supported.
Examples:
e.g. STUDY:::John 3:16
e.g. STUDY:::Jn 3:16; Rm 5:8; Deu 6:4
e.g. STUDY:::KJV:::John 3:16
e.g. STUDY:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4
# [KEYWORD] TEXT
Feature - Change the bible version of the currently active passage on main view.
Usage - TEXT:::[BIBLE_VERSION]
e.g. TEXT:::KJV
e.g. TEXT:::NET
# [KEYWORD] COMPARE
Feature - Compare bible versions of a single or multiple references.
Usage - COMPARE:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE(S)]
Remarks:
1) All installed bible versions are opened for comparison if "[BIBLE_VERSION(S)]:::" is omitted.
2) Multiple bible versions for comparison are separated by "_".
3) If a single reference is entered and bible versions for comparison are specified, verses of the same chapter of the entered reference are opened.
4) Muliple verse references are supported for comparison.
e.g. COMPARE:::John 3:16
e.g. COMPARE:::KJV_NET_CUV:::John 3:16
e.g. COMPARE:::KJV_NET_CUV:::John 3:16; Rm 5:8
# [KEYWORD] PARALLEL
Feature - Display bible versions of the same chapter in parallel columns.
Usage - PARALLEL:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE]
Remarks:
1) Multiple bible versions for comparison are separated by "_".
2) If a single reference is entered and bible versions for comparison are specified, verses of the same chapter of the entered reference are opened.
3) Muliple verse references are supported for comparison.
4) Only the bible version currently active on main view is opened if "[BIBLE_VERSION(S)]:::" is omitted.
e.g. PARALLEL:::NIV_CCB_CEB:::John 3:16
e.g. PARALLEL:::NIV_CCB_CEB:::John 3:16; Rm 5:8
# [KEYWORD] SEARCH
e.g. SEARCH:::KJV:::love
# [KEYWORD] SHOWSEARCH
e.g. SHOWSEARCH:::KJV:::love
# [KEYWORD] ADVANCEDSEARCH
e.g. ADVANCEDSEARCH:::KJV:::Book = 1 AND Scripture LIKE '%love%'
# [KEYWORD] ANDSEARCH
e.g. ANDSEARCH:::KJV:::love|Jesus
alias of, e.g. ADVANCEDSEARCH:::KJV:::Scripture LIKE "%love%" AND Scripture LIKE "%Jesus%"
# [KEYWORD] ORSEARCH
e.g. ORSEARCH:::KJV:::love|Jesus
alias of, e.g. ADVANCEDSEARCH:::KJV:::Scripture LIKE "%love%" OR Scripture LIKE "%Jesus%"
# [KEYWORD] iSEARCH
e.g. iSEARCH:::KJV:::love
# [KEYWORD] SHOWISEARCH
e.g. SHOWISEARCH:::KJV:::love
# [KEYWORD] ADVANCEDISEARCH
e.g. ADVANCEDISEARCH:::KJV:::Book = 1 AND Scripture LIKE '%love%'
# [KEYWORD] ANDISEARCH
e.g. ANDISEARCH:::KJV:::love|Jesus
alias of, e.g. ADVANCEDISEARCH:::KJV:::Scripture LIKE "%love%" AND Scripture LIKE "%Jesus%"
# [KEYWORD] ORISEARCH
e.g. ORISEARCH:::KJV:::love|Jesus
alias of, e.g. ADVANCEDISEARCH:::KJV:::Scripture LIKE "%love%" OR Scripture LIKE "%Jesus%"
# [KEYWORD] INDEX
e.g. INDEX:::Gen 1:1
# [KEYWORD] CROSSREFERENCE
e.g. CROSSREFERENCE:::Gen 1:1
# [KEYWORD] TSKE
e.g. TSKE:::Gen 1:1
# [KEYWORD] COMMENTARY
Feature - Open commentary of a bible reference.
Usage - COMMENTARY:::[COMMENTARY_MODULE]:::[BIBLE_REFERENCE]
Remarks:
1) The last opened commentary module is opened if "[COMMENTARY_MODULE]:::" is omitted.
2) Commentary is opened on study view.
e.g. COMMENTARY:::John 3:16
e.g. COMMENTARY:::CBSC:::John 3:16
# [KEYWORD] COMMENTARY2
Feature - Open commentary of a bible reference.
Usage - COMMENTARY2:::[COMMENTARY_MODULE]:::[BIBLE_REFERENCE]
Remarks:
1) The last opened commentary module is opened if "[COMMENTARY_MODULE]:::" is omitted.
2) Commentary is opened on study view.
3) Bible reference used with "COMMENTARY2:::" is formatted as [BOOK_NUMBER.CHAPTER_NUMBER.VERSE_NUMBER], see examples below.
e.g. COMMENTARY2:::43.3.16
e.g. COMMENTARY2:::CBSC:::43.3.16
# [KEYWORD] COMBO
e.g. COMBO:::Gen 1:1
# [KEYWORD] TRANSLATION
e.g. TRANSLATION:::Gen 1:1
# [KEYWORD] DISCOURSE
e.g. DISCOURSE:::Gen 1:1
# [KEYWORD] WORDS
e.g. WORDS:::Gen 1:1
# [KEYWORD] LEXICON
e.g. LEXICON:::BDB:::H7225
# [KEYWORD] LMCOMBO
e.g. LMCOMBO:::E70002:::ETCBC:::subs.f.sg.a
# [KEYWORD] LEMMA
e.g. LEMMA:::E70002
e.g. LEMMA:::H7225
# [KEYWORD] MORPHOLOGYCODE
e.g. MORPHOLOGYCODE:::E70002,subs.f.sg.a
# [KEYWORD] MORPHOLOGY
e.g. MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND Morphology LIKE '%feminine%'
# [KEYWORD] SEARCHMORPHOLOGY
e.g. SEARCHMORPHOLOGY:::E70002:::feminine
alias of e.g. MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND (Morphology LIKE "%feminine%")
e.g. SEARCHMORPHOLOGY:::E70002:::feminine|noun
alias of e.g. MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND (Morphology LIKE "%feminine%" OR Morphology LIKE "%noun%")
# [KEYWORD] WORD
e.g. WORD:::1:::2
# [KEYWORD] CLAUSE
e.g. Embed in the first clause of Gen 1:1 in MAB
e.g. CLAUSE:::1.1.1:::1
# [KEYWORD] SEARCHTOOL
e.g. SEARCHTOOL:::EXLBP:::Jesus
e.g. SEARCHTOOL:::HBN:::Jesus
e.g. SEARCHTOOL:::EXLBL:::Jerusalem
e.g. SEARCHTOOL:::EXLBT:::faith
e.g. SEARCHTOOL:::EAS:::faith
e.g. SEARCHTOOL:::ISB:::faith
e.g. SEARCHBOOK:::OT_History1:::Abraham
e.g. SEARCHTOOL:::mETCBC:::prep
# [KEYWORD] EXLB
e.g. EXLB:::exlbp:::BP904
e.g. EXLB:::exlbl:::BL636
# [KEYWORD] DICTIONARY
e.g. DICTIONARY:::EAS1312
# [KEYWORD] ENCYCLOPEDIA
e.g. ENCYCLOPEDIA:::ISB:::ISBE3333
# [KEYWORD] SEARCHTHIRDDICTIONARY
e.g. SEARCHTHIRDDICTIONARY:::faith
# [KEYWORD] THIRDDICTIONARY
e.g. THIRDDICTIONARY:::webster:::FAITH
# [KEYWORD] BOOK
e.g. BOOK:::Timelines:::2210-2090_BCE
# [KEYWORD] SEARCHBOOK
e.g. SEARCHBOOK:::faith
# [KEYWORD] SEARCHCHAPTERNOTE
e.g. SEARCHCHAPTERNOTE:::faith
# [KEYWORD] SEARCHVERSENOTE
e.g. SEARCHVERSENOTE:::faith
