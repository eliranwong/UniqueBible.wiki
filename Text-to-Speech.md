# Text-to-Speech Feature

UBA users can access text-to-speech through right-click context menu, Master Control "Miscellaneous" tab and Note Editor "Text Utility" toolbar.

# Text-to-speech Engines

Unique Bible App supports five different text-to-speech engines or modules.  Two of them require internet connection, and the rest does not.

Online Text-to-speech engines:

1) Google Cloud Text-to-speech service - personal credential required (see below); nice voices with support of many languages; voice setup is not required; support speed adjustment and mp3 file export.  Read more at https://cloud.google.com/text-to-speech  To begin and create credential key, read https://cloud.google.com/text-to-speech/docs/before-you-begin

2) Python gTTS package - UBA installs this package for users on startup; no setup is required; support mp3 file export. However, this package does not support speed adjustment.  Read more at https://pypi.org/project/gTTS/

Offline Text-to-speech engines:

3) Apple macOS built-in tts engine - read https://github.com/eliranwong/UniqueBible/wiki/Use-Apple-macOS-Built-in-Text-to-speech

4) Espeak - online tts engine for Linux users; support speed adjustment and multiple languages; setup is required, e.g. https://github.com/eliranwong/ChromeOSLinux/blob/main/multimedia/espeak.md

5) QTextToSpeech - built-in qt tts engine; support multiple languages on Windows and macOS; setup of non-default voices is required; support speed adjustment.  However, its behaviour varies across different platforms.  In addition, it does not support mp3 file export.

# Setup of Google Cloud Text-to-speech

Google Cloud Text-to-speech offers more features than the rest of the engines UBA supports.  However, it requires extra steps for setup:

1) Create a credential key for Google Cloud text-to-speech service and download it. Read for details at https://cloud.google.com/text-to-speech/docs/before-you-begin

2) Rename the credential key file to "credentials_GoogleCloudTextToSpeech.json"

3) Place the credential key file "credentials_GoogleCloudTextToSpeech.json" in UniqueBibleApp folder.

# Config flags

You may set config flags via menu UniqueBible > Config Flags:

<img width="310" alt="Screenshot 2022-05-27 at 12 26 45" src="https://user-images.githubusercontent.com/25262722/170690864-dc8ab513-1219-46fa-85ea-7b6987d1cff3.png">

If "credentials_GoogleCloudTextToSpeech.json" is in place, UBA uses Google Cloud Text-to-speech engine automatically.

If "credentials_GoogleCloudTextToSpeech.json" is in not place, the follow config flags control which text-to-speech engine is used.

> forceOnlineTts - in case both online and offline engines are available, UBA uses offline engines by default unless users set this option on to instruct UBA to use online tts engines instead.

> espeak - enable this option on Linux to uses espeak tts engine when "forceOnlineTts" is disabled.

Enter "speech" in search field to quickly locate the two items mentioned above.

<img width="831" alt="Screenshot 2022-05-27 at 12 25 53" src="https://user-images.githubusercontent.com/25262722/170690960-d2a454a6-72d4-44b1-95e2-556091e19ecd.png">

# Select Default Text-to-Speech Voice:

Default Text-to-Speech Voice is uses with "Speak" feature triggered from right-click context menu:

<img width="635" alt="Screenshot 2022-05-27 at 12 42 10" src="https://user-images.githubusercontent.com/25262722/170692746-e8735c93-9920-4d1b-93f1-c619440ff01e.png">

Default text-to-speech language is configurable via Material menu layout: UniqueBible > Other Preferences > Select Default Text-to-speech Voice.

<img width="1165" alt="Screenshot 2022-05-27 at 12 36 40" src="https://user-images.githubusercontent.com/25262722/170692060-68b81780-33d5-4e64-b519-bdac362cde6a.png">

# Select Second and Third Text-to-speech Voices

Users can have two more handy text-to-speech buttons displayed on the second top toolbar.  With three buttons in place, users can quickly use three different voices to read selected or entered text.  For example, users who study original bible languages may like to select English, Hebrew and Greek voices for the three buttons.

<img width="434" alt="second_voice" src="https://user-images.githubusercontent.com/25262722/171733797-6fe73c12-a261-47f6-b0a2-5539248f16f0.png">

The second and the third instant TTS buttons are visible only if you define the second and the third voices via material menu layout menu.

<img width="689" alt="second_voice2" src="https://user-images.githubusercontent.com/25262722/171733801-8a799d28-5f16-42d3-88d6-ac0fdec7e527.png">

# Select non-default Voices

You can select non-default voices via right-click context menu, master control "Miscellaneous" tab or note editor.

<img width="1280" alt="Screenshot 2022-05-27 at 12 41 25" src="https://user-images.githubusercontent.com/25262722/170692678-0704002a-3f0e-4379-aee5-d9dfbb08c80f.png">

# Changing Text-to-Speech Language on Miscellaneous Tab

From version 21.78, changing text-to-speech language on Master Control Miscellaneous tab changes default text-to-speech language.

Therefore, users can allow quickly change the default text-to-speech language by calling Miscellaneous tab with keyboard shortcut Ctrl+M.

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/tts_miscellaneous_tab.png">

# Adjust speed

You can adjust speed via Master Control Miscellaneous tab.

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/tts_adjust_speed.png">

As mentioned above, all text-to-speech engines, supported by UBA, except python gTTS package, supports speed adjustment.

# Multi-line Editing

You can make use of multi-line editor in note editor and text-to-speech features together.

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/tts_note_editor.png">

# MP3 File Export

These feature is supported only if you use the online tts engines UBA supports.

1) Select text

2) Right-click > select "Save as MP3"

<img width="1264" alt="Screenshot 2022-05-27 at 12 46 34" src="https://user-images.githubusercontent.com/25262722/170693464-eddc5c1f-2d82-406d-bfbf-733107492de1.png">

3) Specify file location and file name

<img width="631" alt="Screenshot 2022-05-27 at 12 47 19" src="https://user-images.githubusercontent.com/25262722/170693443-a396f1ae-3e77-4971-b82c-ee152986ac3e.png">

# Micron shortcuts

Micron shortcut users can use the following key combo:

> Ctrl+Shift+T - read selected text with default text-to-speech voice

> Ctrl+Shift+Q - close media player, so stop playing
