#Commands

For the required permissions:
* Unmarked - Both DrumBot and the user invoking the command need the permission.
* Marked with an asterisk (*) - Only the user invoking the command needs the permission.
* Marked with a carrot (^) - Only DrumBot needs the permission.

Note, DrumBot will ignore all commands enacting administrative action on a role higher than DrumBot's highest role.

Using a `~help` should show all of the commands that you can completely run. 

##Current Commands

|Command|Subcommand|Required Permissions|Format|Notes|
|:--|:--|:--|:--|:--|:--|
|`search`|N/A|None|`~search <Term>`|Searches the current channel's log for a certain term.|
||`all`|None|`~search all <Term>`|Searches all unignored channels logs for a certain term.|
|`channel`|`ignore`|Manage Channels*|`~channel ignore <Channel Mention(s)>`|Disables bot from searching the mentioned channels using `search all`. Channel can still be searched with normal `search`|
||`unignore`|Manage Channels*|`~channel unignore <Channel Mention(s)>`|Enables bot to search the mentioned channels using `search all`.|
|`mute`|N/A|Mute Members|`~mute <User Mention(s)>`|Server mutes 1+ members.|
|`deafen`|N/A|Deafen Members|`~deafen <User Mention(s)`|Server deafens 1+ members.|
|`unmute`|N/A|Mute Members|`~unmute <User Mention(s)>`|Server unmutes 1+ members.|
|`undeafen`|N/A|Deafen Members|`~undeafen <User Mention(s)`|Server undeafens 1+ members.|
|`kick`|N/A|Kick Members|`~kick <User Mention(s)>`|Kicks 1+ members from the server, can still rejoin|
|`ban`|N/A|Ban Members|`~ban <User Mention(s)`|Bans 1+ members from the server|
|`prune`|N/A|Manage Messages|`~prune <Message Count>`|Deletes the past <Message Count> messages in the current channel|
|`role`|`add`|Manage Roles|`~role add <Role Name> <User Mention(s)>`|Adds a role to 1+ members|
||`remove`|Manage Roles|`~role remove <Role Name> <User Mention(s)>`|Removes a role from 1+ members|
||`nuke`|Manage Roles, Manage Server*|`~role nuke <Role Name>`|Removes a role from all members on the server|

##Planned Commands
|Command|Subcommand|Required Permissions|Format|Notes|
|:--|:--|:--|:--|:--|:--|
|`role`|`get`|Manage Roles^|`~role get <Role Name>`|Gives the user a certain role. Role must be publicly available via `role allow`|
||`give`|Manage Roles^|`~role give <Role Name>`|Removes the specified user|
||`allow`|Manage Roles|`~role allow <Role Name>`|Allows any user to use `role get` to get the specified role|
||`disallow`|Manage Roles|`~role disallow <Role Name>`|Disallows any user from using `role get` to get the specified role`|
||`ban`|Manage Roles|`~role ban <Role Name> <User Mention(s)>|Prevents 1+ members from getting the specified role through any method.|
||`unban`|Manage Roles|`~role unban <Role Name> <User Mention(s)>|Allows 1+ members to get the specified role after being banned from it|
|`temp`|`ban`|Ban Members|`~temp ban <Duration> <User Mentions(s)>`|Temporarily bans 1+ members from the server for a specified duration. Unbans them afterward|
||`addrole`|Manage Roles|`~temp addrole <Duration> <Role Name> <User Mention(s)`|Temporarily adds a role to 1+ members for a specified duration. Removes it afterward.|
||`removerole`|Manage Roles|`~temp removerole <Duration> <Role Name> <User Mention(s)`|Temporarily removes a role to 1+ members for a specified duration. Adds it back afterward.|
||`nukerole`|Manage Roles, Manage Server*|`~temp nukerole <Duration> <Role Name>`|Temporarily removes a role from all members on the server. Adds it back afterward.|
||`mute`|Mute Members|`~temp mute <Duration> <User Mention(s)>`|Temporarily server mutes 1+ members for a specified duration|
||`deafen`|Deafen Members|`~temp deafen <Duration> <User Mention(s)`|Temporarily server deafens 1+ members for a specified duration|
