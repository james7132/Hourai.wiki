0. [Configuration (Using the Bot)](#Configuration (Using the Bot))
 0. [Custom Commands](#Custom Commands)
    0. [Creating/Editing Custom Commands](#Creating/Editing Custom Commands)
    0. [Deleting Custom Commands](#Deleting Custom Commands)
    0. [Adding Randomization](#Adding Randomization)
    0. [Viewing the source response for a command](#Viewing the source response for a command)
    0. [Viewing all available custom commands](#Viewing all available custom commands)
 0. [Changing the bot's prefix](#Changing the bot's prefix)
0. [Configuration (Running the Bot)](#Configuration (Running the Bot))

# Configuration (Using the Bot)
## Custom Commands
Custom commands are created through the `~command` command. These are largely harmless `echo` like commands that simply respond with a expected response.
### Creating/Editing Custom Commands
The format for creating commands via`command` is `~command <name> <response>`. For example, `~command ping pong` will create a command `~ping`, with the response "pong". Editing commands uses the same interface, running `~command ping pong pong` will edit `~ping` to respond with `pong pong"
### Deleting Custom Commands
Running `~command <name>` without a response will delete the command from the server.
### Adding Randomization
In the response of custom commands, you can use the syntax `(a|b c|d|...|z)` to randomly select between the available choice. 

Examples of Randomization:
```
(dog|cat) => "dog" or "cat".
(dog|cat)(dog|cat) => "dogdog", "dogcat", "catdog", or "catcat".
(dog(wolf|cat)|cat) => "dogwolfcat", "dogcatcat", or "cat".
```
### Viewing the source response for a command
To dump the exact source response, as it was written when it was created/edited, use the `~command dump <name>`. It will dump it into chat.
### Viewing all available custom commands
`~help` will provide a list of all available custom commands under the `Custom` command group. 
## Changing the bot's prefix
Normally, the bot responds to the standard prefix of `~`. This can be changed, on a per-server level via ``~config prefix`` command. For example `~config prefix ,` will change the bot prefix to `,`, the bot will no longer respond to `~` based commands: `~echo hello world` will not work, but `,echo hello world` will. The prefix is set to only be one character long, and the prefix will only use the first character.

# Configuration (Running the Bot)
Everything regarding how the bot is configured to run is configured via the config JSON file. It must be stored at `/var/bot/hourai/config.json` for production versions. `/var/bot/hourai/test_config.json` is for Debug configurations.

It is advised to run two separate [Discord applications](https://discordapp.com/developers/applications/me) due to the connection rate limit of 1000 connections a day, and use one for long standing production uses, and another for debug uses.

Example config.json:
```json
{
    "CommandPrefix": "~",
    "Version": "v0.3.0-alpha",
    "SuccessResponse": ":thumbsup:",

    "LogDirectory": "/var/log/hourai",
    "DbFilename": "Server=localhost;database=db;uid=uid;password=password;charset=utf8mb4;",

    "DiscordConfig": {
      "TotalShards": 1
    },

    "Token": "",

    "RedditUsername": "",
    "RedditPassword": "redditPassword",
    "RedditClientID": "redditClientId",
    "RedditClientSecret": "redditClientSecret",
    "RedditRedirectUri": "redditRedirectUri"
}
```
``CommandPrefix`` - The default command prefix used for the bot.  
``Version`` - The current version of the bot.  
``SuccessResponse`` - The basic response for when the bot is successful in completing a command.  
``LogDirectory`` - The base directory for where logs are stored. Both `modlog` files and bot logs will be stored here. The unix user running the bot MUST have read/write access to this directory.  
``DbFilename`` - The connection string for connecting to the MySQL database.  
``Token`` -  The bot's Discord authentication token.
``Reddit*`` - The bot's Reddit authentication credentials.
``DiscordConfig`` - The Discord client configuration  
 * ``ConnectionTimeout`` - the time, in milliseconds, to wait for a connection to complete before aborting (Optional)
 * ``TotalShards`` - The bot runs with a sharded client. This can be used to increase the number of shards used. Necessary if your bot is in >2500 servers. (Optional)
 * ``MessageCacheSize`` - The number of messages per channel that should be kept in cache. Setting this to zero disables the message cache entirely.
 * ``LargeThreshold`` - the max number of users a guild may have for offline users to be included in the READY packet. Max is 250. Default: 250. (Optional)
 * ``AlwaysDownloadUsers`` - whether or not all users should be downloaded as guilds come available. 