# Settings

Settings can be found in `privVars.py`

----

## Example default:

```python
# Private Variables 

DISCORD_WEBHOOK = "https://discord.com/api/webhooks/0b0b0b0b0b0b0b0b" # Not usually required
TOKEN = "0b0b0b0b0b0b0b0b0b0b.0b0b0b.0b0b0b0b0b0b000b0b0b0b0b00b0b0b00b0b"
MONGO_URL = "mongodb+srv://pilot1782:.........@bad-at-coping........mongodb.net/?retryWrites=true&w=majority"
allowJoin = True
```

## All Settings

* `DISCORD_WEBHOOK`
    * The discord webhook for error logging, this is optional
* `TOKEN`
    * The token for your discord bot
* `MONGO_URL`
    * The url for your bot to access the mongodb you setup
* `pingsPerSec = 2400`
    * This is used to determine the max amount of pings the scanner can send out, more pings is faster but has a similar affect as ddosing you home network at higher levels, *adjust with caution*.
* `maxActive = 5`
    * This is the maximum number of independent scanning threads the script uses, increasing this will make your scanner much faster at the expense of your system's performance.
* `useWebHook= False`
    * This is a *legacy* feature that send a message to the webhook each time a server is added to the database, if this is off, you can leave the `DISCORD_WEBHOOK` variable as the default ie: `DSICORD_WEBHOOK= ""`.
* `autoRestart = False`
    * This is for when you have a bot that should continually restart if it crashes, this is disabled by default.
* `masscan_search_path = '...','...'`
    * This is the variable that should hold your masscan executable, ie: `'C:\\tmp\\','C:\\tmp\\masscan64.exe'`
* `allowJoin = False`
    * This is whether or not to allow people to select the join button and test if a server is whitelisted.
    * *Note:* you will have to have js installed and run `npm install`

