Setup Authentication for Google Assistant Unofficial Desktop Client
Melvin. L. Abraham edited this page on Feb 15 · 5 revisions
Device Registration
Head on to Actions Console

Click on the "New Project" button

Actions Console

You will see a "New Project" popup. Enter any project name and set other options accordingly and click on "Create Project button"
Add Project

Now, after your project is created, you will see the "onboarding" page. Just scroll to the bottom and click on the "click here" link right after the text "Are you looking for device registration?" to proceed to Device Registration
Onboarding Page

Wait until your project is created...
Creating Project on Actions Console

Now, you will be landed in the "Device Registration" page. Here, click on "Register Model" button
Device Registration Page

You will see a "Register Model" popup, fill all the details and for device type, select any (eg: light). Then, finally click on "REGISTER MODEL"
Register Model

Now, after you have created a model, you will be asked to download the credentials. Click on "Download OAuth 2.0 credentials"
Download Credentials

Now, you are done with the registration process. But in order to authenticate, you have to "Configure Consent Screen"

Configure Consent Screen
Head on to Cloud Console

In the Navbar beside the logo, click on the button to select a project

Select Project in Cloud Console

You will see a popup titled "Select a project". Click on the "ALL" tab and select the name of the project you just created. Then, press OPEN to continue
Select Project Popup

Now, from the hamburger menu, select "APIs & Services"
APIs and Services Menu

Click on "ENABLE APIS AND SERVICES"
Enable APIs and Services Button

You will be landed in "API Library"
API Library

In the search bar, type "Google Assistant" and click on "Google Assistant API"
API Library Search

Press "ENABLE" button to enable the API
Enable API

Wait until the API is enabled

Now, from the hamburger menu, click on "Credentials"

Click on the "CONFIGURE CONSENT SCREEN"

Credentials Tab

In the OAuth Consent Screen under User Type, select External. Then, click CREATE
OAuth User Type

In the next page, under "App Registration" select your email for "User Support email"
Select Support E-Mail

Scroll down to the bottom of the page. Under "Developer Contact Information", fill in your email address for "Email addresses" and click on SAVE AND CONTINUE
Fill Developer Contact E-mail address

Now skip the "Scopes" screen by clicking on SAVE AND CONTINUE
click on "save and continue" to skip "Scopes" screen

Under "Test Users" click on "ADD USERS" button
Add users under "Test Users"

Under "Add Users", type the email address of the Gmail account that you will use to authenticate (preferably your current Gmail account). You can add multiple Gmail accounts by adding a comma after each of the Gmail accounts.
Type Gmail account email address for authentication

Setting authentication in the app
Run and launch the Google Assistant Unofficial Desktop Client app

Click on the "Settings" button in the top-left corner of the application

Under the "Authentication" section, set the "Key File Path" to the path where you have kept the "OAuth 2.0 Credentials" and leave the "Saved Tokens Path" empty. Now click on "Save" button

Authentication: Set Key File Path

You will be prompted to automatically create a path for "Saved Tokens Path". Click on "Automatically set a path"
Automatically set a Saved Tokens Path

You will be asked to reload the Assistant. Click on "Relaunch Assistant" button
Relaunch assistant

Now, you will be presented with the "Get Token!" screen. An authentication page will be opened in your default browser
Get Tokens screen

Select the preferred Gmail account to authenticate
Choose Gmail account to authenticate

You might come across the following warning: "Google hasn't verified this app". Since the project is created by you, this should be safe to proceed with. Click on "Advanced"
"Google hasn't verified this app" warning screen

Click on "Go to project-xxxxxx (unsafe)"
Go to project link

Now grant permission to the project by clicking on "Allow"
Project Permission

You will now be presented with the authorization code screen. Click on the copy button
Authorization Code Screen

Switch to the application and paste the code in the respective field. Now click on "Submit"
Paste Authorization Code

You will be prompted to relaunch the app again. Click on "Relaunch Assistant"
Now, you are all set! You can finally use the Google Assistant Unofficial Desktop Client and customize it the way you want... 😉

Experiencing an issue?
You can check out the Frequently Asked Questions (FAQ).

Other References
Device Registration using UI:

https://developers.google.com/assistant/sdk/guides/library/python/embed/config-dev-project-and-account
Device Registration using Command Line Tool:

https://developers.google.com/assistant/sdk/reference/device-registration/register-device-manual