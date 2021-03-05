# Custom Python Script

UBA can run your own python script when it starts up.

# How?

On "Set Config Flags" window, enable "customPythonOnStartup".

Enter your customised script in "custom.py", located in UniqueBible folder.

# Example

The following example script set popover window's width and height relative to the screen size.

Enter the following lines in file "custom.py" and start up UBA, with option "customPythonOnStartup" enabled.

> import config

> config.popoverWindowWidth = config.appWidth * 3/4
> config.popoverWindowHeight = config.appHeight * 3/4
