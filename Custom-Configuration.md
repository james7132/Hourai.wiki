Hourai is highly customizable. It supports 

# Uploading and Downloading Configuration
Hourai's configuration on a per-server basis is handled using a single [YAML](https://en.wikipedia.org/wiki/YAML) configuration file. Uploading a config file involves uploading the YAML file directly to Discord as an attachment, or linking a download URL to the file in the message, while invoking the command `~config upload`. Downloading the config file can be done via the `~config dump` command, and Hourai will upload a copy of the config to the Discord channel.

In the future, there will likely be a web interface for writing/reading the config file, but this is currently unimplemented.

# Configuration Contexts
The configuration is separated into multiple **configuration contexts**, each of which has a separate set of configuration rules for the bot to follow.

The **Global Configuration Context** applies to the entire server. This is the root node of the configuration file.

**Channel Configuration Contexts** applies only to a single channel. These are child nodes of the `channel` base node.

```yaml
on_message: # this on_message handler is in the global context
  execute: echo this is the global context
channels:
  general:
    on_message: # this on_message handler is the #general channel context
      execute: echo this is the #general channel context
```

All of the following are available configuration options within a configuration context.

## Event Handlers
Each context can be used to respond to a set of common events that occur in each context. 

|Event|Description|
|:--|:--|
|`on_message`|Fired each time a message is sent. If in a channel context, only fires when a message is sent in that explicit channel.|
|`on_join`|Fired each time a member joins the server.|
|`on_leave`|Fired each time a member leaves the server.|
|`on_ban`|Fired each time a member is banned from the server.|

## Filtering Events
Each event has a set of filters that allow the bot to respond to only certain events.

**`content`**

Example:

## Evaluatable Variables
The configuration allows for a number of evaluateable strings, where pre-defined global variables will be replaced with special values:

|Variable|Replaced Values|
|:--|:--|
|`$author`|A mention to the original author of the source message. Only available on an event/command that came from a user message.|
|`$user`|A single user associated with the event. Usually the first user in `$users`|
|`$users`|A space separated list of all user mentions in the source message. Only available on an event/command that came from a user message.|
|`$channel`|The channel associated with the current event. Not available in the global context.|
|`$channels`|A space-seperated list of all channel mentions in the source message. Only available on an event/command that came from a user message. Not available in the global context.|
|`$server`|The name of the server. Not available in the global context.|

# Command Aliases
Shortcut commands or **Command Aliases** can be created using the `aliases` root directive. They represent direct 1:1 mappings to help make complex commands easier to execute.

**NOTE:** Command aliases MUST be defined in the global context.

```yaml
aliases:
  hi: echo hi $author
  # Aliased commands are evaluatable constructs, and support variables
  silenced: temp role add 1.00:00 Silenced $users
```
The above example will cause the custom command `~hi` to output "hi @<Command User>", and `~silence @userA` to temporarily add the Silenced role to userA for one day.