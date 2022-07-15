These steps are required for [Notes Backup with Google Drive](https://github.com/eliranwong/UniqueBible/wiki/Notes-Backup-with-Google-Drive).

1. Create a [Google Cloud project]((https://developers.google.com/workspace/guides/create-project)

Call the project "Unique Bible App"

![Screenshot from 2022-07-15 19-42-33](https://user-images.githubusercontent.com/806056/179325006-4311b936-a3a5-4640-8edf-adbc36465ddc.png)

2. Create [OAuth client ID credentials](https://developers.google.com/workspace/guides/create-credentials#oauth-client-id)

Go to [Menu > APIs & Services > Credentials](https://console.cloud.google.com/apis/credentials)

Click on "Create Credentials" at the top and select "Oauth client ID".

![Screenshot from 2022-07-15 19-50-57](https://user-images.githubusercontent.com/806056/179325424-360aef5c-fb4c-4d06-a5c8-e45b52369ff2.png)

Select "Desktop App" for Application type.

Enter "Unique Bible App" for name.

It will then show a window that says "OAuth client created".  Click on the "Download JSON" link.  It will download a file like "client_secret_1234567890.apps.googleusercontent.com.json".  Rename this file to "credentials.json" and place it in the UBA root folder.

3. 
  


