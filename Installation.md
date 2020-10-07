### Installation index
1. [Install flow app in Teams](https://github.com/burnwalled/Important-email-to-Teams-chat/wiki/Installation#install-flow-app-in-teams)
2. [Download package](https://github.com/burnwalled/Important-email-to-Teams-chat/wiki/Installation#download-package)
3. [Import ZIP-Package to Power Automate](https://github.com/burnwalled/Important-email-to-Teams-chat/wiki/Installation#import-zip-package-to-power-automate)
4. [Test flow](https://github.com/burnwalled/Important-email-to-Teams-chat/wiki/Installation#test-flow)

***

### Install flow app in Teams

In Teams client go to Apps. Search for and click on flow and click add for me.

![Install Flow app in Teams client](https://raw.githubusercontent.com/burnwalled/Important-email-to-Teams-chat/main/Pics/InstallTeamsFlowApp.gif)

***

### Download package

Open this [link](https://github.com/burnwalled/Important-email-to-Teams-chat/blob/main/Important%20Email%20to%20Teams%20chat/ImportantEmailtoTeamsChat_20201007072459.zip) and download the zip-package.

Note where you saved the ZIP-package for the next step, with Edge browser the file will most possibly be saved under your downloads folder on your computer.

![Download zip package](https://raw.githubusercontent.com/burnwalled/Important-email-to-Teams-chat/main/Pics/download-zip-package.gif)

***

### Import ZIP-package to Power Automate

Go to [Power Automate portal](https://flow.microsoft.com) and login with your work account.

Open "My flows" and click on Import.

Click "Upload" and choose the ZIP-package you downloaded earlier and click "OK".

![Open my flows, click import, click upload and choose zip-package](https://raw.githubusercontent.com/burnwalled/Important-email-to-Teams-chat/main/Pics/Import1.gif)

Before we can import we need to create connectors for the related resources if you haven't used them earlier. We need to do this for all four connectors. If we press on the action icon button next to any resource and after that click on "Create new" a new tab will open, "Connections".
Click on "New Connection". And in the top right corner search for Teams and at the Teams connection click the create icon (+).
Click Create, login with your work account. Repeat this step with searching for all four connections and create them.

Connections:
* Microsoft Teams
* Office 365 Users
* Content conversion
* Office 365 Outlook

![Create connections](https://raw.githubusercontent.com/burnwalled/Important-email-to-Teams-chat/main/Pics/Import2.gif)

When all four related resource connections are added we go back to the tab were the import is showing. We press on the action icon button again next to all four connections, choose your newly added connection and then click save.

You will notice that the "Import" button in the low right corner lights up when you have saved all your connections correctly, click "Import" and your new flow is complete.

![Finishing the import](https://raw.githubusercontent.com/burnwalled/Important-email-to-Teams-chat/main/Pics/Import3.gif)

***

### Test flow

From another email account, compose a new email and send to your work account marked as Important.
When the email is received to your email the flow bot will post a chat message to you in Teams including the important email info.

![Screenshot of posted adaptive card by Flow bot](https://raw.githubusercontent.com/burnwalled/Important-email-to-Teams-chat/main/Pics/postedadaptivecard.PNG)

