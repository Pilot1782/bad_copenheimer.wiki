# WARNING: This installation guide is depreciated! Use [this guide](https://github.com/Pilot1782/bad_copenheimer/wiki/Installation-(New-Bot)) for the new bot.

## Installation 

**1: Bot Setup**

Go to [Discord Dev Portal](https://discord.com/developers/applications) and create a new discord bot or using another bot and copy the bot token.

-----
**2: File Setup**

Download the source code and unzip or clone the repository.

### Setup
Run setup.py by 
`python3 setup.py`

or by double clicking. 

Fill out the requested information and you should be ready to run. If you want to change other defaults, such as timeout, or ip ranges, edit "settings.json" and edit the corresponding values, if you are wondering what all of the settings are, check out the [Settings Page](https://github.com/Pilot1782/bad_copenheimer/wiki/Settings), if you are uncomfortable with working with json files, you can edit the file [here](https://jsonformatter.org/json-editor) and after editing the values on the right, hit the left arrow in the center panel and copy the json into you settings file.

### Verify

To verify your installation open `settings.json` and check that all of the variables are correct. Then open `.env` (this may be hidden) and verify the path is correct.

**4:**
### Running the bot:
`python3 dis-bot.pyw` Or `Double clicking dis-bot.pyw`

#### Linux Users Using Masscan

Masscan requires root access to run thus meaning that the bot needs root privileges, if you are not comfortable running a bot you downloaded from the internet with the highest level of privileges, install java 8 or later and use qubo scanner instead.

**5:**
### In Discord:
Run `/help` to get a list of all commands.