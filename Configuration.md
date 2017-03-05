0. [Configuration (Using the Bot)](#Configuration (Using the Bot))
 0. [Custom Commands](#Custom Commands)
 0. [Changing the bot's prefix](#Changing the bot's prefix)
0. [Configuration (Running the Bot)](#Configuration (Running the Bot))

# Configuration (Using the Bot)
## Changing the bot's prefix
Normally, the bot responds to the standard prefix of `~`. This can be changed, on a per-server level via ``~config prefix`` command. For example `~config prefix ,` will change the bot prefix to `,`, the bot will no longer respond to `~` based commands: `~echo hello world` will not work, but `,echo hello world` will. The prefix is set to only be one character long, and the prefix will only use the first character.

# Custom Commands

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