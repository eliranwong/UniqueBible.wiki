# Context Menu

Context menu features help users to study selected text or content further.

Most features this menu offer work on the text selected by users.

<img width="349" alt="context_menu_sections" src="https://user-images.githubusercontent.com/25262722/170014453-458845a6-8687-40ff-9dc7-46b01d64b3fb.png">

# 1 - Work with Content Display

Display content in different ways:

Options - Console, New Window, Full Screen

# 2 - Work with Bible Verse Reference

This sections work with selected verse references.  Users can open in different locations, open with different bible versions, or open in comparison layouts.

> Open References in - open selected references in a location users choose

> Open Full Reference with Bible Version - open selected reference with a chosen version.

> Open Bookless Reference with Bible Book - open selected bookless reference (see example 2 below) in a chosen book.

> Compare Reference Side by Side - open selected reference in side-by-side comparison layout

> Compare Reference Row by Row - open selected reference in row-by-row comparison layout

Remarks: When comparison features are triggered, the following bible versions are used for comparison:
* for Material menu layout users, versions selected in "Multiple Bible Version Selection" drop down menu are used.
* for other menu layout users, favourite bibles defined in config.py are used. 

Example 1 - Select a few verse references from a pdf file opened on Study Window, then right-click and select Open Reference in > Bible Window:

<img width="1440" alt="open_reference" src="https://user-images.githubusercontent.com/25262722/170020186-f1058e67-8414-43f6-abab-a212f58ad099.png">

Example 2 - In the following screenshot, references indicated do not contain a book name.  According to the context, the author refers to the Fourth Gospel, i.e. John.  In this case, users can select a reference, e.g. 6:37, then right-click and select "Open Bookless Reference with Bible Book > John.

<img width="536" alt="bookless_reference" src="https://user-images.githubusercontent.com/25262722/170018779-1ae63ee0-cb9d-4ad9-ad4c-43f4ba028522.png">

# 3 - Work with Clipboard / Third-party Applications

This section works with clipboard or direct content for usage with other applications.

> Copy - copy selected text.  Users can include verse reference with selected text or copy only bible references within selected text.

> Copy all - copy all content either in plain text or html codes.

> Export to - either plain text, pdf file, word document or html file.

# 4 - Work with Search Features

> Instant Highlight - search for and highlight selected text in the opened content.

> Search - search for selected text with various search options via Master Control Search tab.

> Search [currently opened bible version] - search for selected text in the currently opened bible version

> Search [currently opened bible book] - search for selected text in the currently opened bible book

> Search Other Bible Books - search for selected text in other bible books

> Search Other Bible Versions - search for selected text in other bible versions

> ...

Other search options are quite self-explanatory.  They search for selected text from various kinds of biblical resources.

# 5 - Work with Text-to-speech Features

> Speak - The first item in this section use default text-to-speech voice to read selected text.  Users can define default text-to-speech voice from menu, UniqueBible > Other Preferences > Select Default Text-to-speech Voice.

> Text-to-speech - select a voice here to read selected text

> Save as MP3 - this feature is available only if you use Google Cloud text-to-speech service or gTTS python package.

# 6 - Work with Translation Features

This section uses Watson translator and Google translate to translate selected text.

# 7 - Work with Context Plugins

This section uses context plugins to work on selected text.

Users can add context plugin via menu Resources > Add > Github Context Plugins.

Users can also enable or disable plugins via menu Plugins > Enable Individual Plugins