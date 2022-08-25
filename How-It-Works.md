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