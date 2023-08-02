# Setting up requirements
To run the server, you must first install certain dependencies:
* The repository itself. Clone the repository.
* JDK 17 or later (20 Recommended). See [here](https://www.oracle.com/uk/java/technologies/downloads/) for a download link. Once installed, you may need to restart your machine. This is necessary to run the server .jar file.
* purpur.jar for Minecraft 1.18.2 (Build 1632 recommended). See [here](https://purpurmc.org/downloads/1.18.2) for a download link. Once downloaded, place the file on the root folder of the repository. This is the server file itself.
* [ProtocolLib-5.0.0.jar](https://github.com/dmulloy2/ProtocolLib/releases/tag/5.0.0), [LibsDisguises-10.0.35-Free.jar](https://www.spigotmc.org/resources/libs-disguises-free.81/update?update=502514), [MythicMobs-5.2.6.jar](https://mythiccraft.io/index.php?pages/official-mythicmobs-download/), all of which should be placed in the plugins folder.

## Optional Enhancements
These additional plugins and requirements may make your development and testing experience better.
* [EssentialsX-2.20.0.jar](https://essentialsx.net/downloads.html) for various useful commands that can be leveraged during testing. For example, it provides kit commands, as well as better spawn configuration. This is highly useful in playtesting.
* [Multiverse-Core-4.3.1.jar](https://www.spigotmc.org/resources/multiverse-core.390/update?update=424085) for creating 'arena' worlds. Playtesting is best done in multiple, stable, non-variable environments. Multiverse-Core allows for creating such worlds easily.
* [SkinsRestorer-14.2.1.jar](https://www.spigotmc.org/resources/skinsrestorer.2124/) if you are running your server in offline mode for testing. LibsDisguises will be unable to load skins in offline mode unless this plugin is installed.

## Configuring your server
Once all dependencies are installed, run `Start Server.ps1` from a Command Prompt or Terminal window. This will automatically generate the `server.properties` file, and start the server. If you wish to change any of the server properties, stop the server and edit them.

# Starting the server
Once the server has been configured to your liking, simply run `Start Server.ps1`. At this point, it should be possible to connect to the server using your ip and the port you configured (the default being 25565). You can also connect using the localhost ip (`127.0.0.1:<your port>`).

## Basic Commands
Once you are in-game, you will want to familiarise yourself with the [MythicMobs commands](https://git.mythiccraft.io/mythiccraft/MythicMobs/-/wikis/Commands-and-Permissions). The most important commands for testing are:
* `/mm m spawn <mob name> <quantity, optional, default 1>` - spawns the specified MythicMob. 
* `/mm m killall` - kills all living MythicMobs
* `/mm reload` - reloads the MythicMobs plugin, causing it to load any changes done to mob, item and skill files. Notably, mobs that have already been spawned will not be updated with the latest changes. You must spawn any mobs again.

## Command Aliases
The server's `commands.yml` file contains two commands to accelerate development:
* `/r` Shorthand for 'reset' - the command heals the player, repairs player equipment, kills all mobs (including Mythic Mobs), and reloads MythicMobs.
* `/s <mob name>` Shorthand for 'spawn' - the command spawns the given MythicMob.