# Files

## dis-bot.pyw

This is the main file and what you run when starting the bot. It uses custom methods from funcs.py and handles discord integration and bot commands.

## funcs.py

All of the custom methods are stored here to increase readability in the main files.
This has turned into a black box with several unused functions.

## stopper.pyw

This is what will allow you to cancel a scan without killing the python process through taskmanager or taskkill.

## setup.py

This sets up the settings and imports the needed packages.
After it finishes it will create setup_done.yay

## setup_done.yay

This file is used by the setup script to determine if it needs to import packages. Removing this will not break the main bot but running the setup script again will import the packages and create the file again.

## log.txt

This is the log and will consist of any error that occur, it includes the timestamp of the error and the full output.

## settings.json

This contains all of the settings for the bot.

## Others

Other files are used for certain packages like poetry (pyproject.toml/poetry.lock) or for github (.github)


# Actually How It Works

Dis-bot being the main bot initializes funcs.py and importing it to use its classes and import any needed packages 
Then defines all of the variables needed

Below about `line 60`

A small check for linux users who are using masscan as it requires root

Below about `line 78`

Defining all discord commands:
- server_scan
    - uses the provided ipv4 range and tests them for standard minecraft responses then appends them to the json list
- status
    - pings the provided ipv4/hostname to get information about it
- help
    - info about the commands

Below about `line 262`

Small error handling

Define startup for use with multiprocessing

Below about `line 280`

Print some debugging info

Start the discord bot and the discord shutdown bot

Error Handling