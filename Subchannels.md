* Server is separated into single channels and channel-groups
* Channel Groups are declared by the server owner or someone with Manage Channels permission `subchannel create group`
* Subchannels in a channel group can be created in one of several ways:
 * A Channel Group Mod uses the `subchannel create` command.
 * Any user uses `subchannel vote` in the main channel of a groups. Other users vote YES or NO. Yes adds one vote, No subtracts one. If above a certain threshold, the subchannel will be created and all YES voters will be added to it.
* Subchannels in a channel group can be deleted in one of several ways:
 * A Channel Group Mod uses the `subchannel delete` command.
 * A Server Mod uses the `subchannel delete group` command.
 * The last user in a subchannel leaves it.
 * Activity in the last 10 days falls below a specified global threshold (messages per day). This can be set with `subchannel threshold`. There will be a 1 day warning before this happens.
* Subchannels have gated access. Micromanaging permissions on a user by user basis. 
 * Users may join a subchannel via `subchannel join`.
 * Users may leave a subchannel via `subchannel leave`.
 * Channel Group Mods can kick a user out via `subchannel kick`
 * Channel Group Mods can ban a user from joining via `subchannel ban`
* Channel Group Mods can be promoted or demoted by Server Mods via the `subchannel promote` and `subchannel demote` commands.
 * Channel Group Mods's commands only work in the channel group they have been modded in.
 * Server Mods are automatically Channel Group Mods on all channel groups.

|Command|Permissions|Notes|
|:--|:--|:--|:--|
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
|`subchannel votethreshold <Count>|Manage Server|Sets the global vote threshold to create subchannels.|