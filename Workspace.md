# Workspace

Workspace helps users to focus on grouped resources for bible study.

From version 30.69, UBA added a Workspace window, to which users can add multiple content to it.

The added content, which can be read-only or editable, is shown as individual window within the Workspace window.

<img width="1440" alt="overview" src="https://user-images.githubusercontent.com/25262722/174283873-32e9d7db-cde0-4441-a616-218314b0f659.png">

# Show Workspace

The Workspace window is displayed when users click the button indicated below or add new content to Workspace.

<img width="1440" alt="ws1" src="https://user-images.githubusercontent.com/25262722/173866666-fb4bf454-2de4-466d-a804-950ddce5fe7d.png">

# Add content via Side Toolbars

Bible Window content can be quickly added to Workspace via the left toolbar [Material menu layout only].

<img width="272" alt="ws2" src="https://user-images.githubusercontent.com/25262722/173866605-0dec613b-f34c-46cc-a33f-9a68b4a9bff0.png">

Study Window content can be quickly added to Workspace via the left toolbar [Material menu layout only].

<img width="261" alt="ws3" src="https://user-images.githubusercontent.com/25262722/173866620-bd956176-6701-4e53-a87f-5c0a86a5abed.png">

# Add content via Context menu

More options to add content to Workspace via right-click context menu.  These options are accessible via most windows including the bottom window.

You can add all content, text selection only or bible references in text selection.

<img width="752" alt="via_context_menu" src="https://user-images.githubusercontent.com/25262722/174290829-ba3457de-51e9-4cdd-a5d5-3e3761abfba5.png">

# System Tray Integration

You can launch Workspace of add clipboard text to Workspace via System Tray

<img width="616" alt="SystemTray" src="https://user-images.githubusercontent.com/25262722/174283868-a3ba2255-046e-4645-a137-a3e1a7ba9168.png">

# Side Bar Buttons

<img width="34" alt="workspace_sidebar" src="https://user-images.githubusercontent.com/25262722/174391960-6c35643a-5884-43ab-af15-f23904ccf818.png">

From top to bottom:

- Refresh: Reload all windows according to <a href="https://github.com/eliranwong/UniqueBible/wiki/Workspace#auto-save-and-saving-order">saving order</a>.

- Load Workspace from Directory: Workspace default directory is "workspace", you can save workspace files into multiple different directories for different study materials and load them with this button.

- Save Workspace in Directory: You can make use of this feature to save different grouped content into different directories.

- Create Reference Book from Workspace: Create a UBA reference book.  Users can locate or open the created book via Master Control Library 1 tab.  Created file is named as the name of directory which contains the Workspace files.  By default, Workspace directory is "workspace".  Therefore, the reference book created by default is named as "workspace.book".

- Tile: Arrange windows with "Tile" style.

- Cascade: Arrange windows with "Cascade" style.

- Clear All: Close all opened windows.

- Text Editor: launch the Workspace built-in mini text editor.

- Open Document in Reader: Open Document in Reader.  Supported formats: "txt", "uba", "csv", "doc", "docx", "eml", "epub", "gif", "jpg", "jpeg", "json", "html", "htm", "mp3", "msg", "odt", "ogg", "pdf", "png", "pptx", "ps", "rtf", "tiff", "tif", "wav", "xlsx", "xls".  If selected file is an image, text is extract from the image via OCR feature.

- Open Document in Editor: See description above, the only difference is that the content is opened in editor instead of reader.

- Insert Image into Reader: Insert image into reader without text extraction mentioned above.

- Insert Image into Editor: Insert image into editor.

- Instant Highlight: Search for words and highlight them in all windows.

- Remove Instant Highlight: Remove all instant highlights.

- Main Window: Show UBA main window.

- Help button: Launch web browser to open this wiki page.

# Mini Text Editor

Workspace has a built-in mini "Text Editor".

Buttons from left to right:

* Change Window Title

* Save as UBA note file

* Swap between HTML format or plain text style

* Search field for finding text quickly

<img width="472" alt="mini_text_editor" src="https://user-images.githubusercontent.com/25262722/174283863-137799a4-96b1-4c6e-b83b-19906b1cb5ed.png">

# Search Text

You can use instant highlight feature to search for words and highlight them in all windows.

<img width="1440" alt="workspace_search" src="https://user-images.githubusercontent.com/25262722/174284242-189b2973-d7b3-49d4-abfa-42e4f4b3ad5e.png">

# Auto-Save and Saving Order

Workspace has auto-save feature.  As there are multiple windows, users can choose the following options for saving window content.  This affects how content is loaded and arranged next time Workspace is launched.

If order is CreationOrder (the default), the windows are sorted in the order in which they were inserted into the workspace. 

If order is StackingOrder , the windows are listed in their stacking order, with the topmost window as the last item in the list. 

If order is ActivationHistoryOrder , the windows are listed according to their recent activation history.

You can configure it via Material menu "Other Preferences > Select Workspace Saving Order"

<img width="740" alt="savingOrder" src="https://user-images.githubusercontent.com/25262722/174283877-3c3d4d4d-9101-4e0f-bbb7-369634700e2f.png">