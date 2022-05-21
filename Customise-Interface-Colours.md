<img width="1440" alt="colours" src="https://user-images.githubusercontent.com/25262722/168187975-e4fe844d-1be7-4991-bf62-f55adabbefd6.png">

# Switch to Material Menu Layout FIRST

Our latest Material menu layout supports colour customisation.  To proceed, switch to Material menu layout first.

Read for instructions about switching at:

https://github.com/eliranwong/UniqueBible/wiki/Material-Menu-Layout#switch-to-material-menu-layout

# Themes

Select a theme to set an overall colour tone.  Read about themes at:

https://github.com/eliranwong/UniqueBible/wiki/Themes

# Further Colour Customisation

With Material menu layout, further Colour Customisation is possible, in addition to theme selection.  Below is a brief description.

# Basics

Colour appearance of Material menu layout icons are controlled by the following configuration values.

> widgetBackgroundColor - Widget background color in 'material' menu layout.

> widgetForegroundColor - Widget foreground color in 'material' menu layout.

> widgetBackgroundColorHover - Widget background color when a widget is hovered in 'material' menu layout.

> widgetForegroundColorHover - Widget foreground color when a widget is hovered in 'material' menu layout.

> widgetBackgroundColorPressed - Widget background color when a widget is pressed in 'material' menu layout.

> widgetForegroundColorPressed - Widget foreground color when a widget is pressed in 'material' menu layout.

> maskMaterialIconBackground - config.maskMaterialIconColor applies to either background or foreground of material icons.  Set it to True to apply the mask to background.  Set it to False to apply the mask to foreground.

> maskMaterialIconBackground - Use this color for masking material icons.

> lightThemeTextColor / darkThemeTextColor - Text colour displayed on dark / light theme.

> lightThemeActiveVerseColor / darkThemeActiveVerseColor - Active verse colour displayed on dark / light theme.

> textSelectionColour - Colour for text selection

# Manual Modification

You can edit the configuration values manually.

1) Exit UBA first, and make sure UBA is not running when you edit configuration values.

2) Use a text editor to edit values in file UniqueBible/config.py, for example:

> materialIconMaskColor = 'red'<br>
> maskBackground = False<br>
> pushButtonBackgroundColor = 'black'<br>
> pushButtonForegroundColor = 'red'

3) Start UBA and you should see the values above give you the following result.

<img width="1002" alt="Screenshot 2022-04-27 at 21 41 24" src="https://user-images.githubusercontent.com/25262722/165627820-9c583836-cc78-45cb-857b-3228776641f2.png">

# Customise Colour with GUI Dialog

Even you can edit config.py manually, we recommend you to use GUI dialog instead.

1) To open the GUI dialog for colour customisation, open from menu: UniqueBible > Appearance > Customise Colour

<img width="601" alt="Screenshot 2022-05-16 at 10 19 17" src="https://user-images.githubusercontent.com/25262722/168560730-d56e581d-8113-4db7-b677-9452ba05d4ff.png">

2) Click on button on the left column to start editing individual values.

<img width="513" alt="colour_customisation_dialog" src="https://user-images.githubusercontent.com/25262722/169650139-778ed78f-7c08-4c60-b307-61fcd5500b92.png">

3) With Colour Picker dialog, you can either manually enter a value or use a mouse click to select a colour or pick a screen colour.

<img width="534" alt="Screenshot 2022-05-10 at 13 55 04" src="https://user-images.githubusercontent.com/25262722/167639257-72d7b641-b611-4050-b84a-541c64730537.png">

You may check colour codes at https://htmlcolorcodes.com/color-names/ if you want do manual entries.

# Save a Copy of Your Own Choices

With "Save as" and "Load my settings" buttons, you can save a copy or different copies of your own colour choices and load it as you want.

<img width="513" alt="colour_customisation_dialog_import" src="https://user-images.githubusercontent.com/25262722/169650466-b11a4962-0845-4fc3-a62a-ef7eae2bad90.png">

For demonstration purpose, we provide two colour customisation sample files, "sample.color" and "sample_eliran.color".  You can find them in UBA home directory, UniqueBible/.

* "sample.color" - a sample set of colours chosen by a 10-year-old kid.
* "sample_eliran.color" - a sample set of colours chosen by Eliran Wong.

Click "Load my settings" and select "sample.color" or "sample_eliran.color", and you will see the changes as below:

Load "sample.color" to get the following result:

<img width="1440" alt="Screenshot 2022-05-16 at 10 03 52" src="https://user-images.githubusercontent.com/25262722/168558417-ee9d94d3-e8ee-4a21-bba7-1a57cb297297.png">

Load "sample_eliran.color" to get the following result:

<img width="1440" alt="sample_eliran" src="https://user-images.githubusercontent.com/25262722/169650136-e5cf6c6f-cf8b-48ec-a6f4-7e1cd5e84b6c.png">

# Go Back to Default Colours

If anything goes wrong, you can always go back to the default colours by clicking the "Default" button, as indicated below:

<img width="513" alt="colour_customisation_dialog_default" src="https://user-images.githubusercontent.com/25262722/169650469-4bcb86b3-46ea-4489-8a37-21cf5de7c0ca.png">

# Screenshots

<img width="1439" alt="Screenshot 2022-05-10 at 14 21 14" src="https://user-images.githubusercontent.com/25262722/167638416-085ee0ba-82bf-43ca-997f-68632583eb3f.png">

<img width="1440" alt="Screenshot 2022-05-10 at 14 19 52" src="https://user-images.githubusercontent.com/25262722/167638471-b8f70c62-183f-43f3-98be-66463198b3d2.png">

<img width="1440" alt="Screenshot 2022-05-10 at 14 18 39" src="https://user-images.githubusercontent.com/25262722/167638499-3d875424-6fbe-4248-9023-351210871f18.png">

