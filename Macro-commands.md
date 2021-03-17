## Keyword commands

Goto to another part of the macro file

```
:Label

Goto Label
```

Lines that start with `config.` can access config values and also perform expressions

```
config.test = 0
config.test = config.test + 1
```

If command

```
if config.test == 0
. displayMessage equals 0
elif config.test == 1
. displayMessage equals 1
else
. displayMessage not 0 or 1
fi
```

## UBA commands

Any non-keyword command will be processed as a UBA command

```
MAIN:::KJV:::John 3:16
COMPARE:::John 3:16
PARALLEL:::NIV_CCB_CEB:::John 3:16
```

## Macro dot commands

Macro dot commands execute methods in MainWindow.py

### Application Window

Full size

. fullsizeWindow

Medium size

. twoThirdWindow

Top half

. topHalfScreenHeight

Bottom half

. bottomHalfScreenHeight

Left half

. leftHalfScreenWidth

Right half

. rightHalfScreenWidth

Move window

. moveWindow x, y

### Study Window 

Set the size of the study window.  0 removes study window.  4 maximizes study window.

. setParallelSize [0-4]

### Instant Window

Set the size of the instant window.  0 removes instant window.  3 maximizes instant window.

. setInstantSize [0-3]

Enable/disable instant information

. enableInstantInformation

. disableInstantInformation

### Toolbars

Show/hide main toolbar

. showMainToolBar

. hideMainToolBar

Show/hide secondary toolbar

. showSecondaryToolBar

. hideSecondaryToolBar

Show/hide left side toolbar

. showLeftToolBar

. hideLeftToolBar

Show/hide left side toolbar

. showRightToolBar

. hideRightToolBar

### Font

Set the font size

. setFontSize [1-100]

### Bible view

Reloads the current record

. reloadCurrentRecord

### Misc

Pause the macro execution and wait for a key press

. pause


## Examples

[Macro examples](https://github.com/eliranwong/UniqueBible/wiki/Macro-examples)


