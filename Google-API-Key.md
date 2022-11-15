# Introduction

Unique Bible App Desktop version support use of Google API Key for displaying Google Maps when users:

* Read Exhaustive Library of Bible Locations articles with config flag "alwaysDisplayStaticMaps" disabled.  With config."alwaysDisplayStaticMaps" set to False, UBA embeds a Google maps within Exhaustive Library of Bible Locations articles.

* Create customised Google Maps with multiple bible locations pinned via UBA menu plugin "<a href='https://github.com/eliranwong/UniqueBible/wiki/Bible-Locations'>Bible Locations</a>".

It is optional to get a Google Maps API Key.  Without an API key, google maps can still be displayed, but with marks "For development purposes only" on it.  It would be nice to get an API key to get rid of the marks.

# Get a Google Maps API Key

Go to https://mapsplatform.google.com and click "Get Started".

At the time of writing this wiki page, Google offers $200 monthly usage credit for no charge:

<img width="638" alt="get_200_ussage_montly_credit_for_free" src="https://user-images.githubusercontent.com/25262722/178036598-dc92a110-d609-4366-994e-7a0e685fc7c1.png">

![enable_google_map_platform](https://user-images.githubusercontent.com/25262722/178160848-1097b27d-eb55-4979-8a51-3efa20955971.png)

The monthly usage credit should be enough for general use of UBA menu plugin "Bible Locations".

# Configuration

After you created a Google Maps API key:

1. Go to https://console.cloud.google.com/apis/dashboard
2. Select "Credentials"
3. Select "Show Key" at the right end of your newly created "Maps API Key"
4. Copy your Maps API Key

<img width="1440" alt="Locate_maps_api_key" src="https://user-images.githubusercontent.com/25262722/178034335-f1b480f0-4116-487e-ba20-ad14e972de5d.png">

5. Select from menu "UniqueBible > Other Preferences > Enter Google API Key"

<img width="562" alt="enter_api_key" src="https://user-images.githubusercontent.com/25262722/178118042-1b35c1c0-bd8d-4624-af58-3fc8bf2c6308.png">

6. Paste your Google Maps API Key into the entry field
7. Select "OK".

<img width="204" alt="enter_api_key2" src="https://user-images.githubusercontent.com/25262722/178118045-d3256db9-f175-4b85-aef2-3aa2b7550614.png">

# Setting Key Restrictions

This is optional, but to enhance security and protect your API key from being potential misuse from others, you may want to set up key restrictions.

Below shows steps to allow your Maps API key to be used with Unique Bible App desktop / webtop version.

1. Go to https://console.cloud.google.com/apis/dashboard
2. Select "Credentials"
3. Select your newly created "Maps API Key"

<img width="1440" alt="Locate_maps_api_key" src="https://user-images.githubusercontent.com/25262722/178034335-f1b480f0-4116-487e-ba20-ad14e972de5d.png">

4. In section "Application Restrictions", select HTTP referrers (web sites)"
5. Select "Add Item"
6. Enter \_\_file_url\_\_/[UniqueBibleApp_home_folder_path]/htmlResources/*

For example, in our example shown below, our Unique Bible App home folder path is "/Users/username/uniquebibleapp-webtop/UniqueBible".

Therefore, we entered "\_\_file_url\_\_//Users/username/uniquebibleapp-webtop/UniqueBible/htmlResources/*"

<img width="1440" alt="setup_key_restrictions" src="https://user-images.githubusercontent.com/25262722/178034366-ed3f41c6-e5ea-427b-919e-6b308ad48e86.png">

Remarks:

* For webtop version users, the key restriction should be '\_\_file_url\_\_//config/UniqueBible/htmlResources/*'.

* On Chrome OS, UBA desktop version is running on Crostini Linux container.  Users need to enter the Linux path for Google Maps to be displayed on Study Window, like '\_\_file_url\_\_//home/username/uniquebibleapp-webtop/UniqueBible/htmlResources/\*'.  However, they also need to enter the file path recognised by the parent OS for Chrome browser on Chrome OS to open a Google Map.  To locate the path, simply click the 'Web Browser' button to open a Google map.  At first, the map may fail to be displayed.  Copy the path from the link address field of the browser and add a restriction entry, like '\_\_file_url\_\_//media/fuse/crostini_xxxxxxxxxxxxxxxxxxxxx_termina_penguin/uniquebibleapp-webtop/UniqueBible/htmlResources/\*'.

On Android devices, users, who run <a href="https://github.com/eliranwong/UniqueBible/wiki/Web-Version-%5Bavailable-OFFLINE%5D">http-server</a> version via <a href="https://github.com/eliranwong/UniqueBible/wiki/Install-Termux-on-Android">Termux</a>, need to set, e.g.:

> localhost:8080/*

> 127.0.0.1:8080/*

> [ip]:8080/*, where [ip] is the ip assigned to your Android device, if you want other people on the same network use the server running on your phone.

On Android devices, users, who run <a href="https://github.com/eliranwong/UniqueBible/wiki/Terminal-Mode">terminal</a> mode via <a href="https://github.com/eliranwong/UniqueBible/wiki/Install-Termux-on-Android">Termux</a>, need to set:

> \_\_content_url\_\_/com.termux.documents/document/*

7. Do not forget to select "Save" to save the restriction you defined.

<img width="601" alt="save_settings" src="https://user-images.githubusercontent.com/25262722/178034411-6007c56b-42ce-4818-9558-9dd1f1e34580.png">

Read more at: https://developers.google.com/maps/documentation/javascript/get-api-key