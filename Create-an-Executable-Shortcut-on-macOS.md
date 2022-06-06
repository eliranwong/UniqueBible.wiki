# Create an Executable Shortcut on macOS

With UBA installed, you can create an executable shortcut on macOS.

With that, you can launch UniqueBible.app from Applications directory or a spotlight search.

<img width="1095" alt="spotlight" src="https://user-images.githubusercontent.com/25262722/171364099-e1829f0d-4d5e-42c3-a189-54a0640c4bda.png">

Steps:

1. Open Automator

2. Create a workflow

3. Save as an Application

4. Change Icon

# 1 - Open Automator

Launch Automator from Applications directory

<img width="804" alt="automator1" src="https://user-images.githubusercontent.com/25262722/171370447-ed96aad7-6d12-4ef3-9bf0-c8df969c7cbb.png">

Choose "Application"

<img width="1012" alt="automator2" src="https://user-images.githubusercontent.com/25262722/171370442-c1b2817e-451a-4b76-b0f1-548a970335b6.png">

# 2 - Create a workflow

Drag the file UniqueBible/uba.sh to the Automator.

[Please note that the file we work on here is "uba.sh" not "uba.py"]

<img width="1440" alt="appShortcut1" src="https://user-images.githubusercontent.com/25262722/172221045-e5094c6f-1a9e-49e7-b74b-3a71aefbc859.png">

In search field, enter "open", and drag "Open Finder Items" to the area on the right side.

<img width="1060" alt="appShortcut2" src="https://user-images.githubusercontent.com/25262722/172221068-5990a4f1-3ae1-4def-b737-2560b7ed9e61.png">

Change the "Open with" option to "Other"

<img width="238" alt="workflow3" src="https://user-images.githubusercontent.com/25262722/171370414-bcb85992-bef7-4fe8-ad51-1315f856d3c6.png">

Locate and open "Utilities"

<img width="812" alt="workflow4" src="https://user-images.githubusercontent.com/25262722/171370408-5f155680-ad61-49bd-b6b7-0bc1eabbaf61.png">

Select "Terminal"

<img width="809" alt="workflow5" src="https://user-images.githubusercontent.com/25262722/171370405-aa128662-a66e-4398-9da3-a29313b73757.png">

# 3 - Save as an Application

Select "Save" from "File" menu.

<img width="1056" alt="appShortcut3" src="https://user-images.githubusercontent.com/25262722/172221072-f5879353-2a94-4716-8d89-0f7a0f14f21f.png">

Enter "UniqueBible" next to "Save As:" and change "Where" option to "Applications"

<img width="420" alt="save2" src="https://user-images.githubusercontent.com/25262722/171370602-d1b84819-5826-429d-b1f7-315264d013f0.png">

Select "Save".

<img width="349" alt="save3" src="https://user-images.githubusercontent.com/25262722/171370610-7e782bc7-b796-4c10-901a-a741357f3b03.png">

# 4 - Change Icon

Locate "UniqueBible" app in Applications directory.

<img width="757" alt="save4" src="https://user-images.githubusercontent.com/25262722/171370611-dbb4d009-9013-4444-af6f-e72465fbf6c8.png">

Right-click the UniqueBible app in Applications directory, and select "Get Info".

<img width="364" alt="replace_icon0" src="https://user-images.githubusercontent.com/25262722/171368880-58852997-58f6-42d9-9e8a-2f9a7f0c017f.png">

Drag the UniqueBible.app icon from UniqueBible/htmlResources/UniqueBibleApp.png to the top part of the "Info" panel.

<img width="1012" alt="replace_icon1" src="https://user-images.githubusercontent.com/25262722/171368887-04782bc1-97e2-4747-9906-02ee98803d1f.png">

<img width="997" alt="replace_icon2" src="https://user-images.githubusercontent.com/25262722/171368908-8c626213-4512-4a88-bee5-7c588f0871ce.png">

# Launching the Shortcut for the First Time

System asks users for access permission for the first run.  Simply select "OK"

<img width="268" alt="appShortcut4" src="https://user-images.githubusercontent.com/25262722/172221074-8db96f6c-a6f4-4f9f-9304-70ba1fcfd7ca.png">

# Done!

You can now launch Unique Bible app from Applications directory or spotlight search.

<img width="806" alt="Applications_folder" src="https://user-images.githubusercontent.com/25262722/171364973-213166b7-2c2f-41e6-895d-d67f5c2d2735.png">

<img width="1440" alt="open" src="https://user-images.githubusercontent.com/25262722/171365509-b66e8a1d-b917-4216-b068-5a3ee442018f.png">
