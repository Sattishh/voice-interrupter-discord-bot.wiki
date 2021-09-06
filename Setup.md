## Install Node.JS
Go to **[Click Me](https://nodejs.org/en/download/)** and download the installer. 
Go through the installation wizard and make sure that both **Node** and **NPM** are added into your PATH. 

#### Verify Node.JS
To verify that NodeJS is installed and working, open your Command Prompt and write "npm". If no errors show up, you have installed NodeJS. If an error comes up, you most likely don't have **Node** and **NPM** in your PATH.

## Download the Code
Download the zipped version of the code and extract it. 
Your folder should look similar to this:

![](https://i.ibb.co/vV8Cwfx/Screenshot-2021-05-22-203758.png)
> Note: The above image is Windows, but it should look similar on all platforms.<br>
Note: Do not put this in the *Downloads* or *Desktop*. Use a folder within *Documents*

## 📝 Edit the config file
Fill the **config.json** file with: 
* **Discord Bot Token** (_from https://discord.com/developers/applications_ in the Bot Tab)

![](https://i.ibb.co/9cTNgTx/Screenshot-2021-05-24-000027.png)

* **Target User ID** - _Get the User ID of the User you'd like the bot to talk over._

Go to **Discord Settings** > **Advanced** > **Turn on Developer Mode**. This will allow you to copy a User ID when you right click the user. 

* **Annoying Sound** - _The sound which it plays over the Targetted User talking.<br>
Default is set to **"amogus.mp3"** but you can add another mp3 file (add it into the audio folder) and change this file in the **config.json**._

## ⚙ Install dependencies
Run the **firstinstall.bat** file and **secondinstall.bat** file - _This will install all the packages needed for the Discord Bot_

## ✨ Running Bot
Run the **start.bat** file - _This will start running the bot with all your information from **config.json.**_<br><br>
_If the bot says **"Ready to disturb someone"** in the **start.bat** file, it is online and working!_

## Adding the bot to your server
Lastly, you will need to add the bot to your server, you can do this by 
* **Going to  _https://discord.com/developers/applications_ and open the Application of the Bot,**
* **Open the OAuth Tab, scroll down to Scopes,**
* **In the Scopes section, Click on "bot" and Click on the **Copy** Button,**
![](https://i.ibb.co/g3tbRhz/Screenshot-2021-05-24-151520.png)
* **Paste the link in your browser and add the bot into your server!**