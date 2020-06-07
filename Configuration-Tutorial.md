The following page describes the complete sequence to install Boost, configure a game arena and set the game running.

# Installation

* Download the Boost jar file from its [Spigot page](https://www.spigotmc.org/resources/boost-unique-new-minigame-1-12-1-15.75950/).
* Place the jar file into the `plugins` sub-directory of your Spigot or Paper server.
* Start or re-start your server.

Boost will create a sub-directory `boost` under `plugins` and create its initial configuration files in that `plugins/boost` sub-directory.

# Language

Boost can switch languages in game. You can also add translation into your own language.
* You can switch language in game by using `/boost language xx`, replacing `xx` with the code of the language you want to use, e.g. `/boost language cn` to switch to Chinese. 
* `/boost language en` will switch back to English which uses the configuration files with no prefix.

# Creating a Boost world

In its initial configuration, Boost is active (and takes control of certain actions) in all worlds. This is suitable if you are running a server dedicated to Boost.

You can instead have a single server with one or more normal worlds (e.g. survival) and keep Boost in its own world with the following procedure. In this case, Boost event handling and many commands work only in the world(s) designated as Boost worlds.

* Use Multiverse or other multi-world plugin to create a world for Boost. For this tutorial we'll assume the world name is "boostgame".
* Teleport to your new world, "boostgame".
* Run `/boost addgameworld boostgame`.
* If you make a typo or add the wrong world, use `/boost removegameworld xx`, replacing `xx` with the unwanted world name that you want to remove.

You will need to build otherwise interact with the world normally but in normal operation Boost actively stops modification of the world. At this point it is easiest to disable Boost. All configuration commands will remain active even with Boost disabled but it will stop blocking your ability to build and it will stop attempting to teleport you to any pre-set lobby location.

* Run `/boost off`.

# Main Lobby

Since Boost can support multiple game arenas, you need a main lobby. Upon joining the Boost game world (or server) players will be teleported to the main lobby. I recommend that whatever you build for your main lobby, players should not be able to escape into any individual game lobbies.

* Stand in your main lobby area at the point where you want players to appear when they join the Boost world or server.
* Run `/boost setmainlobby`.

You can re-run this command to change the main lobby spawn point.

# Game

# Signs

# Boost Sticks

# Permissions

# Adding a translation
You can translate Boost to a language that's not provided.
* Create copies of the English files with a suitable prefix code, e.g. `cn` is for Chinese and `cn_messages.yml` is `messages.yml` in Chinese.
* Edit [config.yml](https://github.com/pmme/Boost/wiki/config.yml) and add your new language prefix to the `languages:` node.
* Open the files in a text editor and change any text after the `:`, e.g. in `enabled: "Boost enabled"` you can change the text `"Boost enabled"` but you cannot change `enabled:` which is the setting name. Also do not change placeholders, which are text surrounded by `%`, e.g. in `player_lost: "%player%&r&5 is out!"` you cannot change `%player%`. 
* Reload Boost if it's running.
* Use `/boost language` followed by your new language code to load your new files.