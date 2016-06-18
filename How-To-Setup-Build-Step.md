#Prerequisites
Before using the build step in your builds. Make sure you have set-up your lights and IFTTT accordingly. For more details, on how my set-up works, check this page. (TODO: make manual with set-up of IFTTT and Philips Hue).

#1. Set some build settings
Go to the Build tab of your Project and click an existing Build Definition. Set the following settings to get started:
* **Variables** - Create a new variable called hue.smtp.password and make it private (click the lock behind the input field). Enter the password for your smtp account.
* **Options** - Select: Allow Scripts to Access OAuth Token.

#2. Add the task to your workflow
Click the Add build step... button on your existing build definition and find the Send Notification via IFTTT Extension from the Utility category.

Fill in the following fields:
* **Email From** - The e-mailaddress registered in IFTTT as 'trigger from'
* **Included Builds** - (Optional) This is a comma seperated list of builds that need to be checked after completion of the build. Default it scans all the builds within the project.

In the **SMTP Settings** section fill the following fields:
* **Server** - Your SMTP server
* **Username** - Your username (make sure you enter the correct username (with / without the @ sign))
* **Password** - Set to $(hue.smtp.password), to make sure your password is private. Set-up the password according to step 1.
* **Port** - The port used by your SMTP server (mostly 25 (without SSL) or 587 (with SSL))
* **Use SSL** - Most SMTP servers use SSL these days.

In the **IFTTT Settings** section fill the following fields:
* **Email To** - This should be the ifttt e-mail address: trigger@recipe.ifttt.com
* **Hashtag** - (Optional) This should be the hashtag filled in your IFTTT recipe (if you used the "e-mail addresses tagged" option in IFTTT).

In the **Control Options** section select:
* [x] Always Run - Set this to true, this is needed to run the script **always**, also when the build fails. When this is not turned on, your lamps will not turn Red directly.