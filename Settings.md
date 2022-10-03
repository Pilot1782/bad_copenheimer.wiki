# Settings

The settings are located in the `settings.json` file and formatted in json. 

Ex:
```
{
    "word variable":"string",
    "number variable":1234,
    "boolean variable":true
}
```

# TOKEN

This is where your discord bot token goes, copy and paste this from the discord dev portal.

# lower_ip_bound

Specifies the lowest ip the bot will scan in (11.0.0.0 - 255.255.255.255)

# upper_ip_bound

Specifies the highest ip bound the bot will scan.

# threads

Number of threads to use when scanning.

# timeout

How long to wait before declaring a host as offline.

# os

Specify your operating system:

1 = Windows
0 = Linux

# home-dir

The home directory of the bot, this is used for windows compatibility and is auto generated.

# user

The username used when testing a whitelist for a server.
Must be a valid minecraft username.

# password

The password for your minecraft account

# server

Whether or not to start a webserver on bot start, this is used for the mod to show the list of servers that have been found.

# server-port

The port of the server, you should not change this as 8080 is the standard port.

# masscan

Whether or not masscan is installed for those using linux.

# time2

The timeout used for masscan

# debugging

Show extra output, basically like enabling verbose output, useful for debugging an error.

# testing

##  Leave this as disabled (false)

This is for running or testing a function at the bottom of the dis-bot.pyw file instead of running the bot with normal loading.