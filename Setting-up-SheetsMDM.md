### About SheetsMDM

SheetsMDM is a Google Apps Script interface for MicroMDM that displays information about devices that have enrolled in your MicroMDM server, and provides a sample menu interface that you can use to run MDM commands on your devices.

It also provides a web app that can display response data that MDM clients send in response to MDM commands, and allows for automations based on those responses, such as sending device data to another service, like an inventory system.

The web app can also handle calls to or from your clients to provide on-demand MDM actions, such as sending a call from a client to start a VPP app install through Munki using "nopkg" items.  Or sending a package to a client that kicks off a Munki install on-demand.

### Installing SheetsMDM
To set up this SheetsMDM example, complete the following steps. You can copy the contents of the apps script files in this repo to a new Google Apps Script project manually, or you can use the "Google Apps Script GitHub Assistant" Chrome Add-On.

### Using the Google Apps Script GitHub Assistant Add-On
1. Install the Add-On from [Here](https://chrome.google.com/webstore/detail/google-apps-script-github/lfjcgcmkmjjlieihflfhjopckgpelofo) and connect your GitHub account.
2. Fork this repo to get a copy in your own GitHub account.
3. Create a new Google Spreadsheet in your Google Drive account.
4. Open the spreadsheet and give the spreadsheet a name.
5. Select "Tools", then "Script Editor" and give the script project a name.
6. With the Add-On enabled, you should see a "Repository" drop-down near the top. Select the forked sheetsmdm-example repo from your account.
7. Selct the "Pull" button near the top.
8. You will be presented with a dialog showing all the files that will be imported, select the "Pull" button.

### Copying the files manually
If you choose to copy the files manually you will need to copy all of the ".gs" and ".html" files to a Google Apps Script project linked to a Google Spreadsheet.  To do so you can use steps 3-5 above, and then use the file menu to create new script and html files and copy the contents of each needed file into your project.

### Configuring SheetsMDM
After the script files are in place in your Google Apps Script project, you will need to provide details about your MicroMDM instance, and publish the script as a web app.  Then you will provide the web app url to MicroMDM so it can start receiving responses from your devices.
1. Open the `setup.gs` file and put in the information for your MicroMDM server, and save.
2. If you want to use SheetsMDM to send out VPP apps, download a VPP token and upload it anywhere to your Google Drive, making sure it has a unique file name. Then put the filename into the `VPP_Token` variable, and save.
3. Now close your script project tab and refresh your Google spreadsheet.
4. When the spreadsheet is reloaded, it will give an alert pointing you to the "SheetsMDM" menu that will appear at the top. Use the menu to continue setup. You will have to authorize the script under your Google account and then continue with these steps.
5. Select "Tools", then "Script Editor".
6. In the script project window select "Publish", then "Deploy as web app".
7. Make sure the "Me" option is selected in the "Execute the app as" dropdown, and that "Anyone, even anonymous" is selected in the "Who has access to the app" dropdown.
8. Click "Deploy".
9. Copy the URL presented and click "OK".

### Restart Your Server and Use the Web App URL
Now that you have an active web app, you will need to restart your MicroMDM server and give it your web app url using the "-command-webhook-url" option.
1. Stop your running server in its Terminal window.
2. Use the same command to start the server that you used before, but add the command-webhook-url parameter before the tls parameter.  
   `sudo micromdm serve -server-url=NGROK_URL -api-key SUPER_SECRET_TOKEN -filerepo /Users/USERNAME/Documents/micromdm/filerepo -command-webhook-url YOUR_WEBAPP_URL -tls=false`

   `YOUR_WEBAPP_URL` refers to the url that you copied in the last section.

Your SheetsMDM web app is now set up, and connected to your server!

***
To find out what you can do with SheetsMDM, continue to the next section: [[Using SheetsMDM]]
***