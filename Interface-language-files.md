# Notes

Language interface files are located in the `lang` folder. They are in the pattern `language_*.py`.

UBA currently uses IBM Watson for translation services.

# How to add a new language interface file

Run:

`python -m util.LanguageUtil createNewLanguageFile <2 letter language code>`

Example to create Greek language file:

`python -m util.LanguageUtil createNewLanguageFile "el"`

Modify `Languages.py`

Add entry to `code`

Example:  `"Greek Νέα Ελληνικά": "el",`

# How to add a new text string into all language interface files
