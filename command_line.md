
# [KEYWORD] BIBLE
<b>Feature - </b>Open a bible chapter or multiples verses on main or study view.<br>
<b>Usage - </b>BIBLE:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) The bible version currently active on main view is opened by default if "[BIBLE_VERSION]:::" or "BIBLE:::[BIBLE_VERSION]:::" is omitted.<br>
2) If "BIBLE:::" command is called from manual entry via command field or a link within the content on main view, bible text is opened on main view.<br>
3) If "BIBLE:::" command is called from a link within the content on study view and "Bible Display on Study View" is enabled, bible text is opened on study view.<br>
4) If "BIBLE:::" command is called from a link within the content on study view and "Bible Display on Study View" is disabled, bible text is opened on main view.<br>
5) Common abbreviations of bible references are supported.<br>
<br>
<b>Examples:</b><br>
e.g. John 3:16<br>
e.g. Jn 3:16; Rm 5:8; Deu 6:4<br>
e.g. BIBLE:::John 3:16<br>
e.g. BIBLE:::Jn 3:16; Rm 5:8; Deu 6:4<br>
e.g. BIBLE:::KJV:::John 3:16<br>
e.g. BIBLE:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4<br>

# [KEYWORD] MAIN
<b>Feature - </b>Open a bible chapter or multiples verses on main view.<br>
<b>Usage - </b>MAIN:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) The bible version currently active on main view is opened by default if "[BIBLE_VERSION]:::" or "MAIN:::[BIBLE_VERSION]:::" is omitted.<br>
2) Common abbreviations of bible references are supported.<br>
<br>
<b>Examples:</b><br>
e.g. John 3:16<br>
e.g. Jn 3:16; Rm 5:8; Deu 6:4<br>
e.g. MAIN:::John 3:16<br>
e.g. MAIN:::Jn 3:16; Rm 5:8; Deu 6:4<br>
e.g. MAIN:::KJV:::John 3:16<br>
e.g. MAIN:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4<br>

# [KEYWORD] STUDY
<b>Feature - </b>Open a bible chapter or multiples verses on study / main view.<br>
<b>Usage - </b>STUDY:::[BIBLE_VERSION]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) The bible version currently active on study view is opened by default if "[BIBLE_VERSION]:::" is omitted.<br>
2) If "Bible Display on Study View" is enabled, bible text is opened on study view.<br>
3) If "Bible Display on Study View" is disabled, bible text is opened on main view.<br>
4) Common abbreviations of bible references are supported.<br>
<br>
<b>Examples:</b><br>
e.g. STUDY:::John 3:16<br>
e.g. STUDY:::Jn 3:16; Rm 5:8; Deu 6:4<br>
e.g. STUDY:::KJV:::John 3:16<br>
e.g. STUDY:::KJV:::Jn 3:16; Rm 5:8; Deu 6:4<br>

# [KEYWORD] TEXT
<b>Feature - </b>Change the bible version of the currently active passage on main view.<br>
<b>Usage - </b>TEXT:::[BIBLE_VERSION]<br>
e.g. TEXT:::KJV<br>
e.g. TEXT:::NET<br>

# [KEYWORD] COMPARE
<b>Feature - </b>Compare bible versions of a single or multiple references.<br>
<b>Usage - </b>COMPARE:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE(S)]<br>
<b>Remarks:</b><br>
1) All installed bible versions are opened for comparison if "[BIBLE_VERSION(S)]:::" is omitted.<br>
2) Multiple bible versions for comparison are separated by "_".<br>
3) If a single reference is entered and bible versions for comparison are specified, verses of the same chapter of the entered reference are opened.<br>
4) Muliple verse references are supported for comparison.<br>
e.g. COMPARE:::John 3:16<br>
e.g. COMPARE:::KJV_NET_CUV:::John 3:16<br>
e.g. COMPARE:::KJV_NET_CUV:::John 3:16; Rm 5:8<br>

# [KEYWORD] PARALLEL
<b>Feature - </b>Display bible versions of the same chapter in parallel columns.<br>
<b>Usage - </b>PARALLEL:::[BIBLE_VERSION(S)]:::[BIBLE_REFERENCE]<br>
<b>Remarks:</b><br>
1) Multiple bible versions for comparison are separated by "_".<br>
2) If a single reference is entered and bible versions for comparison are specified, verses of the same chapter of the entered reference are opened.<br>
3) Muliple verse references are supported for comparison.<br>
4) Only the bible version currently active on main view is opened if "[BIBLE_VERSION(S)]:::" is omitted.<br>
e.g. PARALLEL:::NIV_CCB_CEB:::John 3:16<br>
e.g. PARALLEL:::NIV_CCB_CEB:::John 3:16; Rm 5:8<br>

# [KEYWORD] SEARCH
e.g. SEARCH:::KJV:::love<br>

# [KEYWORD] SHOWSEARCH
e.g. SHOWSEARCH:::KJV:::love<br>

# [KEYWORD] ADVANCEDSEARCH
e.g. ADVANCEDSEARCH:::KJV:::Book = 1 AND Scripture LIKE '%love%'<br>

# [KEYWORD] ANDSEARCH
e.g. ANDSEARCH:::KJV:::love|Jesus<br>
alias of, e.g. ADVANCEDSEARCH:::KJV:::Scripture LIKE "%love%" AND Scripture LIKE "%Jesus%"<br>

# [KEYWORD] ORSEARCH
e.g. ORSEARCH:::KJV:::love|Jesus<br>
alias of, e.g. ADVANCEDSEARCH:::KJV:::Scripture LIKE "%love%" OR Scripture LIKE "%Jesus%"<br>

# [KEYWORD] iSEARCH
e.g. iSEARCH:::KJV:::love<br>

# [KEYWORD] SHOWISEARCH
e.g. SHOWISEARCH:::KJV:::love<br>

# [KEYWORD] ADVANCEDISEARCH
e.g. ADVANCEDISEARCH:::KJV:::Book = 1 AND Scripture LIKE '%love%'<br>

# [KEYWORD] ANDISEARCH
e.g. ANDISEARCH:::KJV:::love|Jesus<br>
alias of, e.g. ADVANCEDISEARCH:::KJV:::Scripture LIKE "%love%" AND Scripture LIKE "%Jesus%"<br>

# [KEYWORD] ORISEARCH
e.g. ORISEARCH:::KJV:::love|Jesus<br>
alias of, e.g. ADVANCEDISEARCH:::KJV:::Scripture LIKE "%love%" OR Scripture LIKE "%Jesus%"<br>

# [KEYWORD] INDEX
e.g. INDEX:::Gen 1:1<br>

# [KEYWORD] CROSSREFERENCE
e.g. CROSSREFERENCE:::Gen 1:1<br>

# [KEYWORD] TSKE
e.g. TSKE:::Gen 1:1<br>

# [KEYWORD] COMMENTARY
<b>Feature - </b>Open commentary of a bible reference.<br>
<b>Usage - </b>COMMENTARY:::[COMMENTARY_MODULE]:::[BIBLE_REFERENCE]<br>
<b>Remarks:</b><br>
1) The last opened commentary module is opened if "[COMMENTARY_MODULE]:::" is omitted.<br>
2) Commentary is opened on study view.<br>
e.g. COMMENTARY:::John 3:16<br>
e.g. COMMENTARY:::CBSC:::John 3:16<br>

# [KEYWORD] COMMENTARY2
<b>Feature - </b>Open commentary of a bible reference.<br>
<b>Usage - </b>COMMENTARY2:::[COMMENTARY_MODULE]:::[BIBLE_REFERENCE]<br>
<b>Remarks:</b><br>
1) The last opened commentary module is opened if "[COMMENTARY_MODULE]:::" is omitted.<br>
2) Commentary is opened on study view.<br>
3) Bible reference used with "COMMENTARY2:::" is formatted as [BOOK_NUMBER.CHAPTER_NUMBER.VERSE_NUMBER], see examples below.<br>
e.g. COMMENTARY2:::43.3.16<br>
e.g. COMMENTARY2:::CBSC:::43.3.16<br>

# [KEYWORD] COMBO
e.g. COMBO:::Gen 1:1<br>

# [KEYWORD] TRANSLATION
e.g. TRANSLATION:::Gen 1:1<br>

# [KEYWORD] DISCOURSE
e.g. DISCOURSE:::Gen 1:1<br>

# [KEYWORD] WORDS
e.g. WORDS:::Gen 1:1<br>

# [KEYWORD] LEXICON
e.g. LEXICON:::BDB:::H7225<br>

# [KEYWORD] LMCOMBO
e.g. LMCOMBO:::E70002:::ETCBC:::subs.f.sg.a<br>

# [KEYWORD] LEMMA
e.g. LEMMA:::E70002<br>
e.g. LEMMA:::H7225<br>

# [KEYWORD] MORPHOLOGYCODE
e.g. MORPHOLOGYCODE:::E70002,subs.f.sg.a<br>

# [KEYWORD] MORPHOLOGY
e.g. MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND Morphology LIKE '%feminine%'<br>

# [KEYWORD] SEARCHMORPHOLOGY
e.g. SEARCHMORPHOLOGY:::E70002:::feminine<br>
alias of e.g. MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND (Morphology LIKE "%feminine%")<br>
e.g. SEARCHMORPHOLOGY:::E70002:::feminine|noun<br>
alias of e.g. MORPHOLOGY:::LexicalEntry LIKE '%E70002,%' AND (Morphology LIKE "%feminine%" OR Morphology LIKE "%noun%")<br>

# [KEYWORD] WORD
e.g. WORD:::1:::2<br>

# [KEYWORD] CLAUSE
e.g. Embed in the first clause of Gen 1:1 in MAB<br>
e.g. CLAUSE:::1.1.1:::1<br>

# [KEYWORD] SEARCHTOOL
e.g. SEARCHTOOL:::EXLBP:::Jesus<br>
e.g. SEARCHTOOL:::HBN:::Jesus<br>
e.g. SEARCHTOOL:::EXLBL:::Jerusalem<br>
e.g. SEARCHTOOL:::EXLBT:::faith<br>
e.g. SEARCHTOOL:::EAS:::faith<br>
e.g. SEARCHTOOL:::ISB:::faith<br>
e.g. SEARCHBOOK:::OT_History1:::Abraham<br>
e.g. SEARCHTOOL:::mETCBC:::prep<br>

# [KEYWORD] EXLB
e.g. EXLB:::exlbp:::BP904<br>
e.g. EXLB:::exlbl:::BL636<br>

# [KEYWORD] DICTIONARY
e.g. DICTIONARY:::EAS1312<br>

# [KEYWORD] ENCYCLOPEDIA
e.g. ENCYCLOPEDIA:::ISB:::ISBE3333<br>

# [KEYWORD] SEARCHTHIRDDICTIONARY
e.g. SEARCHTHIRDDICTIONARY:::faith<br>

# [KEYWORD] THIRDDICTIONARY
e.g. THIRDDICTIONARY:::webster:::FAITH<br>

# [KEYWORD] BOOK
e.g. BOOK:::Timelines:::2210-2090_BCE<br>

# [KEYWORD] SEARCHBOOK
e.g. SEARCHBOOK:::faith<br>

# [KEYWORD] SEARCHCHAPTERNOTE
e.g. SEARCHCHAPTERNOTE:::faith<br>

# [KEYWORD] SEARCHVERSENOTE
e.g. SEARCHVERSENOTE:::faith<br>
