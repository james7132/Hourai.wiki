For the required permissions:
* Unmarked - Both DrumBot and the user invoking the command need the permission.
* Marked with an asterisk (*) - Only the user invoking the command needs the permission.
* Marked with a carrot (^) - Only DrumBot needs the permission.

Note, DrumBot will ignore all commands enacting administrative action on a role higher than DrumBot's highest role. Using a `~help` should show all of the commands that you can completely run. 

##Public Commands
###Info Module
|Command|Permissions|Notes|
|:--|:--|:--|
|`avatar <User(s)>`|None|Gets the avatar URLs of 1+ members|
|`whois <User>`|None|Provides detailed information about a member|
|`serverinfo`|None|Provides detailed information about the current server|
###Search Module
|Command|Permissions|Notes|
|:--|:--|:--|
|`search <Term>`|None|Searches the current channel's log for a certain term.|
|`search all <Term>`|None|Searches all unignored channels logs for a certain term.|
|`search ignore <Channel(s)>`|Manage Channels*|Disables bot from searching the mentioned channels using `search all`.|
|`search unignore <Channels(s)>`|Manage Channels*|Enables bot to search the mentioned channels using `search all`.|
###Admin Module
|Command|Permissions|Notes|
|:--|:--|:--|
|`kick <User(s)>`|Kick Members|Kicks 1+ members from the server, can still rejoin|
|`ban <User(s)>`|Ban Members|Bans 1+ members from the server|
|`mute <User(s)>`|Mute Members|Server mutes 1+ members.|
|`unmute <User(s)>`|Mute Members|Server unmutes 1+ members.|
|`deafen <User(s)>`|Deafen Members|Server deafens 1+ members.|
|`undeafen <User(s)>`|Deafen Members|Server undeafens 1+ members.|
|`prune <Count>`|Manage Messages|Deletes the last X messages in the current channel|
###Role Module
|Command|Permissions|Notes|
|:--|:--|:--|
|`role add <Role> <User(s)>`|Manage Roles|Adds a role to 1+ members|
|`role remove <Role> <User(s)>`|Manage Roles|Removes a role from 1+ members|
|`role ban <Role> <User(s)>`|Manage Roles|Prevents 1+ members from getting the specified role through any method.|
|`role unban <Role> <User(s)>`|Manage Roles|Allows 1+ members to get the specified role after being banned from it|
|`role nuke <User(s)>`|Manage Roles, Manage Server*|Removes a role from all members on the server|
###Channel Module
|Command|Permissions|Notes|
|:--|:--|:--|
|`channel create <Name>`|Manage Channels|Creates a new public text channel|
|`channel delete <Channel(s)>`|Manage Channels|Deletes 1+ channels from the server|

## Private Commands
|Command|Permissions|Notes|
|:--|:--|:--|
|`getbotlog`|Bot Owner|Gets the bot's console output for the current execution.|

##Planned Commands

###Feed Module
|Command|Permissions|Notes|
|:--|:--|:--|
|`github list`|None|Lists the Github repositories associated with the current server|
|`github add <Repo Name>`|`github` Minimum Role|Adds a Github repository feed to the current channel|
|`github remove <Repo Name>`|`github` Minimum Role|Removes a Github repository feed from the current channel|
|`twitter list`|None|Lists the Twitter feeds associated with the current server|
|`twitter add <Twitter Handle>`|`twitter` Minimum Role|Adds a Twitter feed to the current channel|
|`twitter removes <Twitter Handle>`|`twitter` Minimum Role|Removes a Twitter feed from the current channel|
|`reddit list`|None|Lists the Reddit feeds associated with the current server|
|`reddit add <Subreddit>`|`reddit` Minimum Role|Adds a subreddit feed to the current channel|
|`reddit remove <Subreddit>`|`reddit` Minimum Role|Removes a subreddit feed from the current channel|


|Command|Permissions|Notes|
|:--|:--|:--|
|`role get <Role>`|Manage Roles^|Gives the user a certain role. Role must be publicly available via `role allow`|
|`role give <Role>`|Manage Roles^|Removes the specified user|
|`role allow <Role>`|Manage Roles|Allows any user to use `role get` to get the specified role|
|`role disallow <Role>`|Manage Roles|Disallows any user from using `role get` to get the specified role`|
|`temp ban <Time> <User(s)>`|Ban Members|Temporary `ban`|
|`temp role add <Time> <Role> <User(s)>`|Manage Roles|Temporary `role add`.|
|`temp role remove <Time> <Role> <User(s)>`|Manage Roles|Temporary `role remove`.|
|`temp role nuke <Time> <Role> <User(s)>`|Manage Roles, Manage Server*|Temporary `role nuke`.|
|`temp mute`|Mute Members|Temporary `mute`|
|`temp unmute <Time> <User(s)>`|Mute Members|Temporary `unmute`|
|`temp deafen <Time> <User(s)>`|Deafen Members|Temporary `deafen`|
|`temp undeafen< Time> <User(s)>`|Deafen Members|Temporary `undeafen`|
|`temp channel create <Time> <Name>`|Manage Channels|Temporary `channel create`|
|`subchannel create <Name>`|Manage Channels, Channel Group Mod|Creates a subchannel for the current group. Fails if not in a channel group.|
|`subchannel delete <Channel(s)>`|Manage Channels, Channel Group Mod|Deletes 1+ subchannels from the current group.|
|`subchannel create group`|Manage Channels|Turns current channel into a main channel of a new channel group. Fails if already in a group.|
|`subchannel delete group`|Manage Channels|Deletes all channels in channel group.|
|`subchannel vote <Name>`|None|Starts a vote to create a subchannel. If successful, adds all yes voters to new subchannel`|
|`subchannel list`|None|Lists all subchannels in the current channel group.|
|`subchannel join <Name>`|None|Adds user to the subchannel within the current channel group.|
|`subchannel leave`|None|Removes user to the subchannel within the current channel group. If the last user in a subchannel leaves, it is deleted.|
|`subchannel kick <User(s)>`|Channel Group Mod|Forcefully removes 1+ users from the current subchannel.|
|`subchannel ban <User(s)>`|Channel Group Mod|Bans 1+ users from the current subchannel.|
|`subchannel banlist`|Channel Group Mod|Lists all users banned from the current subchannel|
|`subchannel unban <User(s)>`|Channel Group Mod|Unbans 1+ users from the current subchannel|
|`subchannel promote <User(s)>`|Manage Channels|Promotes 1+ users to Channel Group Mod for the current channel group|
|`subchannel demote <User(s)>`|Manage Channels|Demotes 1+ users from Channel Group Mod to a normal user|
|`subchannel threshold <Count>`|Manage Server|Sets the global activity threshold for subchannels.|

