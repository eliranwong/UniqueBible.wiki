This page describes how to execute a command when creating a book from HTML.

Insert HTML code in the following format:
`<ref onclick="document.title='[UBA command]'">[Text]</ref>`

Examples:
```
<p>
    <ref onclick="document.title='CMD:::start ..\\..\\MP3'">OPEN directory in Windows</ref>
</p>
<p>
    <ref onclick="document.title='CMD:::open ../..'">OPEN directory in Mac</ref>
</p>
<p>
    <ref onclick="document.title='BIBLE:::KJV:::John 3:16'">John 3:16</ref>
</p>
```
