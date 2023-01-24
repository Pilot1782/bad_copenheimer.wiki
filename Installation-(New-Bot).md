# FOR `mongoBot.pyw` and `scanCore.py`

## Installation 

**1: Bot Setup**

Go to [Discord Dev Portal](https://discord.com/developers/applications) and create a new discord bot or using another bot and copy the bot token.

Go to [MongoDB Setup wiki](https://github.com/Pilot1782/bad_copenheimer/wiki/MongoDB-Setup) and follow the instructions.

-----
**2: File Setup**

Download the source code and unzip or clone the repository found [here](https://github.com/Pilot1782/bad_copenheimer/archive/refs/heads/dev-builds.zip).

### Setup

Run `pip install -r requirements.txt`

Create a new file called `privVars.py` with the given contents:

```privVars.py
# privVars.py
DSICORD_WEBHOOK = "https://discord.com/api/webhooks/"
MONGO_URL = "mongodb+srv://"
TOKEN = "1b1b1b1b1b1b1b1b.1b1b1b1b1b1b1b1b.1b1b1b1b1b"
```

----

## Running the scanner

### Requirements

* Masscan
* Linux (WSL/Docker/VM)

Use `scanCore.py` to scan and add to the database.

## Running the Discord Bot

Use `mongoBot.pyw` and have fun in discord.