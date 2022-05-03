# Material Menu Layout ONLY

Icon colour customisation is available only if you use Material menu layout.

To proceed, first make sure you are using Material menu layout.

Select "Material" from menu layout options as shown below:

<img width="665" alt="Screenshot 2022-04-27 at 21 46 16" src="https://user-images.githubusercontent.com/25262722/165627996-f5472a32-97d3-4267-af8b-b3af68eeccb8.png">

# Basics

Colour appearance of Material menu layout icons are controlled by the following configuration values.

materialIconMaskColor - Use this color for masking material icon.

maskBackground - Either mask background or foreground color of material icon. Set True to mask background color. Set False to mask foreground color.

pushButtonBackgroundColor - Push button background color in 'material' menu layout.

pushButtonForegroundColor - Push button foreground color in 'material' menu layout.

pushButtonBackgroundColorHover - Push button background color in 'material' menu layout, when a button is hovered.

pushButtonForegroundColorHover - Push button foreground color in 'material' menu layout, when a button is hovered.

pushButtonBackgroundColorPressed - Push button background color in 'material' menu layout, when a button is pressed.

pushButtonForegroundColorPressed - Push button foreground color in 'material' menu layout, when a button is pressed.

# An Example

To make a colour change, you need to edit the configuration file, UniqueBible/config.py.

1) Make sure you quit UniqueBible app first before you edit the configuration file "config.py".

2) Locate the following default values in the file "config.py"

> materialIconMaskColor = '#e7e7e7'<br>
> maskBackground = True<br>
> pushButtonBackgroundColor = '#e7e7e7'<br>
> pushButtonForegroundColor = 'black'<br>
> pushButtonBackgroundColorHover = '#f8f8a0'<br>
> pushButtonForegroundColorHover = 'black'<br>
> pushButtonBackgroundColorPressed = '#a2a934'<br>
> pushButtonForegroundColorPressed = 'white'

<img width="970" alt="Screenshot 2022-04-27 at 21 44 50" src="https://user-images.githubusercontent.com/25262722/165627800-b2ea0723-865d-46ab-acdd-8b092d5d07f4.png">

3) The following modification changes the icon background colour to black and foreground colour to red:

> materialIconMaskColor = 'red'<br>
> maskBackground = False<br>
> pushButtonBackgroundColor = 'black'<br>
> pushButtonForegroundColor = 'red'

<img width="1002" alt="Screenshot 2022-04-27 at 21 41 24" src="https://user-images.githubusercontent.com/25262722/165627820-9c583836-cc78-45cb-857b-3228776641f2.png">

# Graphical User Interface GUI

You can edit the settings via a GUI dialog available in Material menu layout:

UniqueBible > UBA Preferences > General > Button Colour Customisation

<img width="820" alt="Screenshot 2022-05-02 at 23 12 52" src="https://user-images.githubusercontent.com/25262722/166335926-5f4b279b-d3dd-4fb9-a8f2-7fd9cae8dfbc.png">

Select the button on the left side to change each colour setting.

<img width="498" alt="Screenshot 2022-05-02 at 23 15 07" src="https://user-images.githubusercontent.com/25262722/166335945-7d2d8ada-0f9b-417f-9939-bc58e429fd9b.png">

You can select a colour simply with a mouse click or enter manually if you know actually what you want.

<img width="538" alt="Screenshot 2022-05-03 at 12 14 39" src="https://user-images.githubusercontent.com/25262722/166458284-e6c94ea2-898c-41c1-8269-61c4039c180d.png">

An example of changing colours with GUI dialog.

<img width="1061" alt="Screenshot 2022-05-03 at 12 13 30" src="https://user-images.githubusercontent.com/25262722/166458263-00e140ba-2c66-4fe6-9741-f89991103146.png">

