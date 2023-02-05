# Files

## Libraries

### `funcs.py`

This contains almost all important functions. A lot of them are unused but if you wanna go through, delete them and create a pull request, please do but make sure the bot still works.

### `chat.py`

This is a modified script from quarry that joins a server and lists the online players, it has been modified to be run as a function.

----

## Main scripts

### `mongoBot.pyw`

This is the discord bot that acts as a fancy wrapper for your database.

### `scanCore.py`

This is the scanner that expands your database. It works somewhat efficiently but it can be improved.

#### Acquiring the initial servers

The bot scans a small (/16) range of ips and adds any ips that respond to port 25565 to a que which is parsed through and checked with mcstatus.

#### Checking active ips

Using mcstatus, the scanner gets some information about servers like players online, version etc. which is added to the database.

----

## Other

### They don't really matter