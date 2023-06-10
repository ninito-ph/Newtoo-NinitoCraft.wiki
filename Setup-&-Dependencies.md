# Starting the server
To run the server, the user should open a `Command Prompt/Terminal window`, and call `start.bat`. The server is configured to use 8GB RAM by default - if this is not desired for your host system, input your desired amount. At least 4GB is recommended.

# Requirements
To run the server, you must first install certain dependencies:
* JDK 17 or later (20 Recommended). See [here](https://www.oracle.com/uk/java/technologies/downloads/) for a download link.
* purpur.jar for Minecraft 1.18.2 (Build 1632 recommended). See [here](https://purpurmc.org/downloads/1.18.2) for a download link. Once downloaded, place the file on the root folder of the repository.
* [ProtocolLib-5.0.0.jar](https://github.com/dmulloy2/ProtocolLib/releases/tag/5.0.0), [LibsDisguises-10.0.35-Free.jar](https://www.spigotmc.org/resources/libs-disguises-free.81/update?update=502514), [MythicMobs-5.2.6.jar](https://mythiccraft.io/index.php?pages/official-mythicmobs-download/), all of which should be placed in the plugins folder.

## Optional Enhancements
These additional plugins and requirements may make your development and testing experience better.
* [EssentialsX-2.20.0.jar](https://essentialsx.net/downloads.html) for various useful commands that can be leveraged during testing. For example, it provides kit commands, as well as better spawn configuration. This is highly useful in playtesting.
* [Multiverse-Core-4.3.1.jar](https://www.spigotmc.org/resources/multiverse-core.390/update?update=424085) for creating 'arena' worlds. Playtesting is best done in multiple, stable, non-variable environments. Multiverse-Core allows for creating such worlds easily.
