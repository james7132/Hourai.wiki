# Using the Bot
To start using the bot, use this [link](https://discordapp.com/oauth2/authorize?client_id=208460637368614913&scope=bot&permissions=0xFFFFFFFFFFFF) to authorize the bot as a user on your server. **NOTE: the permissions you give the bot determines what commands are available. You cannot use `~mute` without giving the bot the Mute Members permission.**

For full information on how to customize your bot for your server. See [[Configuration]] for full information on the customization options.

# Building the project
This project is currently dependent on pre-release/custom versions of packages:
 * [.NET Core](https://github.com/dotnet/core/blob/master/release-notes/rc3-download.md)
 * [Discord .NET](https://github.com/RogueException/Discord.Net/tree/dev) - use the MyGet version
 * [RedditSharp](https://github.com/james7132/RedditSharp/tree/proper-rate-limit) - Must be built from source on the `proper-rate-limit` branch. This is the only version that is free of runtime errors that runs on .NET Core.

To build, run `dotnet restore` to restore all dependencies, then run `dotnet build` in the root repository directory to build the project.

To configure/update the connected database, use `dotnet ef database update` in the root directory of the repository to apply migrations to the existing database. If no database exists, it will try to create one.

# Self-Hosting the Bot
TODO(james7132): Fully Document this  
* Note this currently only runs on unix based systems that support .NET Core.
* You will need to be able to build the project from source.
* A filled in configuration JSON file in `/var/bot/hourai` named `config.json` for release versions, and `test_config.json` for Debug versions. An example configuration file is found as `config_example.json`.
* The bot requires a MySQL database to connect to. 