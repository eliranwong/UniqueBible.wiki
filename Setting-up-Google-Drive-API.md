These steps are required for [Notes Backup with Google Drive](https://github.com/eliranwong/UniqueBible/wiki/Notes-Backup-with-Google-Drive).

## 1. Create a [Google Cloud project](https://developers.google.com/workspace/guides/create-project)

Go to [Google Cloud Console](https://console.cloud.google.com) and click on "New Project".

Call the project "Unique Bible App"

![Screenshot from 2022-07-15 19-42-33](https://user-images.githubusercontent.com/806056/179325006-4311b936-a3a5-4640-8edf-adbc36465ddc.png)

## 2. Create [OAuth client ID credentials](https://developers.google.com/workspace/guides/create-credentials#oauth-client-id)

Go to [Menu > APIs & Services > Credentials](https://console.cloud.google.com/apis/credentials)

Click on "Create Credentials" at the top and select "Oauth client ID".

![Screenshot from 2022-07-15 19-50-57](https://user-images.githubusercontent.com/806056/179325424-360aef5c-fb4c-4d06-a5c8-e45b52369ff2.png)

Select "Desktop App" for Application type.

Enter "Unique Bible App" for name.

It will then show a window that says "OAuth client created".  Click on the "Download JSON" link.  It will download a file like "client_secret_1234567890.apps.googleusercontent.com.json".  Rename this file to "credentials.json" and place it in the UBA root folder.

## 3. Enable the Google Drive API with the Oauth credentials.

Go to [Menu > APIs & Services > Library](https://console.cloud.google.com/apis/library)

Search for "google drive api" and click on "[Google Drive API](https://console.cloud.google.com/apis/library/drive.googleapis.com)"

![Screenshot from 2022-07-15 19-59-45](https://user-images.githubusercontent.com/806056/179325882-fa1b1ffc-1e7e-405e-8fa9-2b094f154301.png)

Click on "Manage", then click on "Enable"

![Screenshot from 2022-07-15 19-59-45](https://user-images.githubusercontent.com/806056/179325937-b5a1cbf1-d510-43f7-a6d6-4cfe73ebeef3.png)

Under "Credentials", verify the "Unique Bible App" Oauth is selected.

![Screenshot from 2022-07-15 20-25-12](https://user-images.githubusercontent.com/806056/179326941-d38ff926-aa58-4e09-8af2-12ebf46afb5b.png)

## 4. Configuring Oauth consent screen

Click on "Oauth consent screen" in the left menu. 

Configure the consent screen with:
* Set user type to external
* Enter "Unique Bible App" for name
* Enter your email for support email
* Leave everything else blank

Verify Publishing status is "In Production".

![Screenshot from 2022-07-15 20-29-11](https://user-images.githubusercontent.com/806056/179327098-cdf00110-e7b3-491d-9405-04847a52898b.png)

## Start UBA and run Plugins/Google Drive Notes Backup

When you first run this, it will ask for the Google account to use.

Choose your google account

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/GDrive_notes6.png">

Select "Advanced"

(Do not worry! Our app do NOT collect any of your information.)

(Remarks: You credentials is stored locally on your device.  It is used only for communicating with google-drive.)

(UBA does NOT collect your data.)

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/GDrive_notes7.png">

Select "Go to ..."

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/GDrive_notes8.png">

Select "Allow"</b>

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/GDrive_notes9.png">

Select "Allow"</b>

<img src="https://github.com/eliranwong/UniqueBible/blob/main/screenshots/GDrive_notes10.png">

## Troubleshooting

If you get "Failed to upload bible notes!", look in the console logs to see error messages.

If you see "The OAuth client was deleted" in the console error messages, that means you had either deleted or regenerated the credentials.  If you deleted it, go through the above process to recreate then credentials.  If you regenerate the credentials, delete the file "token.pickle" (this file caches the old credentials), then restart UBA.

