# Text-to-Speech Feature

UBA users can access text-to-speech through right-click context menu "Speak" feature, Master Control "Miscellaneous" tab and Note Editor "Text Utility" toolbar.

# Config flags

We added a config flag "useLangDetectOnTts" in version 21.77, It is set to False by default, because the feature is not always reliable.
    - Turning it on will use python module "langdetect" to detect language on selected text when user uses "Speak" feature from right-click context menu.
    - Turning it off will use Default Text-to-Speech language specified by user.

There are several other config flags related to text-to-speech features.

You may open "Set Config Flags" Window and hover related flags and read description from tooltips.

# Specify Default Text-to-Speech Language:

Default Text-to-Speech Language applies to "Speak" feature from right-click context menu, if config flag "useLangDetectOnTts" is set to False.

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/speak.png">

Default text-to-speech language is configurable via Focus menu layout: UniqueBible > Language Settings > Text-to-Speech Language

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/defat_text-to-speech_language.png">
