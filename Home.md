# Table of Contents
 0. [Command Prefix](#Command Prefix)
 0. Commands
   0. [Standard Commands](#Standard Commands)
   0. [Admin Commands](#Admin Commands)
   0. [Feed Commands](#Feed Commands)
 0. [Blacklisted User/Servers](#Blacklisted Users/Servers)

# Command Prefix
Normally, the bot responds to the standard prefix of `~`. This can be changed, on a per-server level via ``~config prefix`` command. For example `~config prefix ,` will change the bot prefix to `,`, the bot will no longer respond to `~` based commands: `~echo hello world` will not work, but `,echo hello world` will. The prefix is set to only be one character long, and the prefix will only use the first character.

This set of documentation assumes that the bot prefix is unchanged, and uses the `~` prefix.

# Parameter Legend
Many of the commands of the bot take parameters to control what they do. Commands parameters are separated by spaces (' '). If a parameter you are using contains a space (i.e. a name like "Bot Commander") use double quotes (") to tell the bot it is a single parameter.  
`User(s)` - Can be a user's mention, username, nickname, user ID, or username + discriminator.  
`Role(s)` - Can be a role's mention,  name, or ID.  
`Channel(s)` - Can be a channel's mention,  name, or ID.

## Standard Commands
### `~echo <message>`
Repeats a message in chat.
### `~choose <choice(s)>`
Randomly chooses one of the provided selections. Keep in mind that choices are seperate parameters, and thus follow the same [parameter rules](#Parameter Legend) as any other command.
### `~invite`
Provides a link to add the bot to any server.
### `~topic`
Repeats the channel topic in chat.
### `~avatar <User(s)>`
Provides a link to the avatar image for all provided users. Tries to get a 512x512 size image, or as large as possible.
### `~whois <User>`
Provides detailed information about a member. Includes information on: 
* User ID
* Current nickname
* Current game
* Account creation date
* Server join date
* Number of servers the user is seen on.
* Number of servers the user is banned from.
* Avatar image

### `~serverinfo`
Provides detailed information about the current server. Includes information on:
* Server Name
* Server ID
* Server's Owner
* Voice Region
* Server Creation Date
* Member Count
* A list of all roles
* A list of all Channels
* The bot prefix for the server.
* The server image.

##Admin Module
### `~kick <User(s)>`
**Requires:** Kick Members (Both bot and user)  
Kicks all provided users from the current server.
### `~ban <User(s)>`
**Requires:** Ban Members (Both bot and user)  
Bans all provided users from the current server. Does not need users to be on server, though will need the exact user ID to run this.
### `~mute <User(s)>`
**Requires:** Mute Members (Both bot and user)  
Server mutes all provided users.
### `~unmute <User(s)>`
**Requires:** Mute Members (Both bot and user)  
Server unmutes all provided users.
### `~deafen <User(s)>`
**Requires:** Deafen Members (Both bot and user)  
Server deafen all provided users.
### `~undefen <User(s)>`
**Requires:** Deafen Members (Both bot and user)  
Server undeafens all provided users.
### `~move <src> <dst>`
**Requires:** Move Members (Both bot and user)  
Moves all users from `src` voice channel to `dst` voice channel.
### `~nickname <nickname> <User(s)>`
**Requires:** Manage Nicknames (bot)  
**Requires:** Manage Nicknames (user), if you are changing someone else's nickname.  
**Requires:** Change Nicknames (user), if you are changing your own nickname.  
Changes the nicknames of all provided users to a specified name. Must be shorter than 32 characters.
### `~modlog`
Uploads a file containing all of the administrative changes to the current server since the start of the current month.
### `~server permissions <User>`
Lists all server permissions available to a user. Useful for figuring out proper role/permissions configurations for users. If no user is provided, the user who used the command will be used instead.
### `~config prefix <prefix>`
**Requires:** Manage Server (user only)  
Changes the command prefix for the bot on the current server. See [Command Prefix](#Command Prefix) for more information.
### `~role add <Role> <User(s)>`
**Requires:** Manage Roles (user and bot)  
Adds a role to all provided users.
### `~role remove<Role> <User(s)>`
**Requires:** Manage Roles (user and bot)  
Removes a role to all provided users.
### `~role ban <Role> <User(s)>`
**Requires:** Manage Roles (user and bot)  
Bans a role to all provided users. This prevents the user from getting the role, immediately removing it upon acquisition, until they are unbanned from it.
### `~role unban <Role> <User(s)>`
**Requires:** Manage Roles (user and bot)  
Unbans a role to all provided users, allowing them to safely acquire the role again.
### `~role nuke <Role> <User(s)>`
**Requires:** Manage Roles (user and bot)  
Removes all roles from all provided users.
### `~channel permissions <User>`
Lists all channel permissions available to a user in the current channel. Useful for figuring out proper role/permissions configurations for users. If no user is provided, the user who used the command will be used instead.
### `~channel create <Name>`
**Requires:** Manage Channels (user and bot)  
Creates a new channel, open to all users.
### `~channel delete <Channel(s)>`
**Requires:** Manage Channels (user and bot)  
Deletes all provided channels.
### `~temp ban <Time> <User(s)>`
**Requires:** Ban Members (user and bot)  
Temporarily bans all provided users from the server. Unbans them after the time is up. The user will be notified by DM, if possible.
### `~temp mute <Time> <User(s)>`
**Requires:** Mute Members (user and bot)  
Temporarily mutes all provided users. Unmutes them the time is up.
### `~temp unmute <Time> <User(s)>`
**Requires:** Mute Members (user and bot)  
Temporarily unmutes all provided users. Mutes them the time is up.
### `~temp deafen <Time> <User(s)>`
**Requires:** Deafen Members (user and bot)  
Temporarily deafens all provided users. Undeafens themr the time is up.
### `~temp undeafen <Time> <User(s)>`
**Requires:** Deafen Members (user and bot)  
Temporarily undeafens all provided users. Deafens them after the time is up.
### `~temp role add <Time> <User(s)>`
**Requires:** Manage Roles (user and bot)  
Temporarily adds a role to all provided users. Removes it after the time is up.
### `~temp role remove <Time> <User(s)>`
**Requires:** Manage Roles (user and bot)  
Temporarily removes a role from all provided users. Adds it back after the time is up.

### Feeds Commands
The commands all control automatic feed information. They pull information from Discord or other services, and automatically provide posts to the established channels. These include:

* Discord server announcements (join, leave, ban, voice)
* Stream announcements
* Reddit posts to subscribed subreddits.

All of the commands in this module require the following permissions:
**Requires:** Send Messages (bot 
**Requires:** Manage Server (user)
### `~announce join`
Starts/stops the bot from announcing users joining the server in the current channel.
### `~announce leave`
Starts/stops the bot from announcing users leaving/being kicked from the server in the current channel.
### `~announce ban`
Starts/stops the bot from announcing bans from the server in the current channel.
### `~announce voice`
Starts/stops the bot from announcing joining/leaving/moving users within voice channels in the current channel.
### `~announce stream`
Starts/stops the bot from announcing users' streams in the current channel.  
This uses Discord's streamer mode to listen on. All users in the server who use streamer mode will have their streams announced, with links to their Twitch stream in the announcement.
### `~reddit list`
Lists all subreddits that the bot feed into the current channel
### `~reddit add <Subreddit(s)>`
Starts subreddit feed(s) from all provided subreddits into the current channel.
### `~reddit remove <Subreddit(s)>`
Stops subreddit feed(s) from all provided subreddits into the current channel.

## Owner Module
All of these commands only respond to the bot's owner, and are largely for controlling and administrating the bot's general behavior, and are not meant for public use.
### `~log`
Gets the bot's log output.
### `~counters`
Creates a dump of the bot's counters and sends it as a file to the current channel.
### `~join <server ID>`
Scans the provided server for a valid invite link for the owner to use.
### `~kill`
Shutsdown the main bot process.
### `~broadcast <message>`
Broadcasts a message to all available servers's main channel.
### `~stats`
Provides runtime stats for the bot.
### `~rename <Name>`
Renames the bot.
### `~leave <Name>`
Makes the bot leave the current server.
### `~reavatar`
Changes the bot's avatar. Need to provide an uploaded image or a link to an image.
### `~refresh`
Saves all current data from the current server into the bot's database.
### `~refresh all`
Saves all current data from all available servers into the bot's database.
### `~blacklist user <+/-> <User>`
Adds a user to the user blacklist.
### `~blacklist server`
Blacklists the current server from the bot.

##Planned Commands
###Feed Module
|Command|Permissions|Notes|
|:--|:--|:--|
|`twitter list`|None|Lists the Twitter feeds associated with the current server|
|`twitter add <Twitter Handle>`|`twitter` Minimum Role|Adds a Twitter feed to the current channel|
|`twitter removes <Twitter Handle>`|`twitter` Minimum Role|Removes a Twitter feed from the current channel|

|Command|Permissions|Notes|
|:--|:--|:--|
|`role get <Role>`|Manage Roles^|Gives the user a certain role. Role must be publicly available via `role allow`|
|`role give <Role>`|Manage Roles^|Removes the specified user|
|`role allow <Role>`|Manage Roles|Allows any user to use `role get` to get the specified role|
|`role disallow <Role>`|Manage Roles|Disallows any user from using `role get` to get the specified role`|

# Blacklisted Users/Servers
Particular users who abuse the bot, and servers with large numbers of abusive users will be blacklisted from the bot. Blacklisted users will be unable to use any commands, regardless of the current conditions. When a server is blacklisted, the bot will immediately leave, and will leave each time it is added back to the server.
