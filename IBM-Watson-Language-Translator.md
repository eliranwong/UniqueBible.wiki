# IBM-Watson Language Translator

UniqueBible.app desktop version integrates IBM-Watson Language Translator service into right-click context menu, note editor and single-line command line.  You need to install python package "ibm-watson" to use the service in UBA.  If you have pip3 command in place, UBA automatically installs for you.  To manually install, run the following command in terminal:

> pip3 install ibm-watson

# FREE to Use

IBM Cloud Lite account is FREE to use.  IBM Cloud Lite account allows you translate "1,000,000 characters per month at no cost".  You may find a registration link at: https://www.ibm.com/cloud/watson-language-translator/pricing

# Enter Credentials

To use IBM-Watson with UBA, you need to enter your own credentials.

<b>Remarks: </b>UBA does NOT collect your credentials.  Your credentials are stored on your local device only for communicating with IBM-Watson Language Translator service.

To enable IBM-Watson Language Trans:
1) Register an IBM Cloud account (there are several types, the Lite one is FREE)
   You can find a registration link at https://www.ibm.com/cloud/watson-language-translator/pricing
2) After registration, go to login page https://cloud.ibm.com/login to login into your IBM cloud account.
3) Go to Menu > Resource list > Service > Language Translator (You may see screenshots we placed below.)
4) Copy the "API key" and "URL"
5) You are about to edit UBA file config.py, so make sure you are not running UBA while editing this file.
   Close UBA first if it is running.
6) Use a simple text editor to open config.py
7) Paste your apikey to INSIDE the pair of quotation marks of myIBMWatsonApikey = ''
8) Paste your URL to INSIDE the pair of quotation marks of myIBMWatsonUrl = ''
9) Save the file config.py
10) Start UBA
11) To test, run a command on main window command field, TRANSLATE:::en-zh:::testing
12) Or, select a word from a bible chapter, right click and select "Translate into my language"
13) Config flag, 'autoCopyTranslateResult' is turned on for you by default.
<br>Therefore after a translation is done, you can paste the result whereever you like.

# Screenshot on locating your credentials

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/ibm-watson_1.png">

<img src="https://github.com/eliranwong/UniqueBible/blob/master/screenshots/ibm-watson_2.png">