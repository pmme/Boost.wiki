## Click [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml) to see the default contents.

## Languages
Boost comes with multiple languages. You can add your own by providing files with a prefix and adding the prefix to `languages:`.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`languages:` | List languages that can be used. Each is actually the 2 char prefix for the files for that language. |
|`language:` | Currently selected language. Use `language: en` for English, which loads the files with no prefix. |

## Physics
Physics settings control the movement of players when they are boosted (successfully hit or targeted by a boost stick). There are separate horizontal settings for hitting the block they stand on versus hitting the actual player.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`vertical_velocity:` | Speed with which a player is thrown into the air when boosted. |
|`min_horizontal_velocity:` <br/>`max_horizontal_velocity:` | Minimum and maximum speed a player is thrown away from you if you hit them. <br/>Scaled by your distance from them when you hit. |
|`block_hit_horizontal_velocity:` | Speed a player is thrown away from you if you hit the block they're standing on. |
|`target_box_width:` <br/>`target_box_height:` | Width and height of the box to check above the block you hit for a player to Boost. <br/>A larger box width makes it easier to target players from a distance. |
|`cooldown:` | Time in milliseconds that a player must wait after boosting before they can boost again.<br/>Set to 0 to disable but this allows spam-clicking or holding the mouse button.<br/>This is also the duration of the glowing effect if `glow_after_boost:` is enabled.|
|`game_start_boost_delay:` | Time in seconds that all players must wait after a game starts before they can boost themselves or others.<br/>This allows players to get their bearings in the game arena and plan their opening move.<br/>Set to 0 to disable.<br/>See also the `bar:` configuration, below.|

## Database
Player win, loss and games played statistics are stored in a database for display via the leader board commands or signs. You can choose between using an existing MySQL server, which requires extra configuration, or a SQLite local database file, which requires no further configuration.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`SQLite:` | Set `true` for a local database with no configuration required.  <br/>Set `false` for MySQL, which requires `sql:` parameters. |
|`host:` <br/>`port:` | IP address and port for your MySQL server. <br/>`SQLite:` must be set to `false` to use MySQL. |
|`database:` | Name to use for the statistics database for Boost. |
|`user:` <br/>`password:` | Username and password required to connect to your MySQL server. <br/>The login name must have permission to create a new database. |

## World naming
Listing one or more worlds here will limit Boost to working in only those worlds, enabling you to have other game modes or mini games in other worlds, e.g. Survival.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`boost_worlds:` | List of the world names in which the Boost plugin will operate. If this setting is blank Boost will work in all worlds.  <br/>If you have provided a specific world and you find that you cannot build in your main world after installing Boost, check this setting. |

## Main lobby
Upon joining a Boost world or server, players are teleported to the main lobby.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`world:` | Name of the world for the main lobby spawn point. |
|`x:` `y:` `z:` | Coordinates of the main lobby spawn point for players joining the world or server. |
|`yaw:` | Direction to face when teleported to the main lobby spawn point. |

## Sounds
Set the sounds made for specific events or actions in Boost.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`world_sound_range:`| Range in blocks that some sounds played in the world can be heard.|
|`tick:`    | Clock tick during the final 5 seconds before a game starts. |
|`join:`    | Joining a game while it is queuing. |
|`leave:`   | Leaving a game. |
|`start:`   | Announces the game has started. |
|`win:`     | Indicates you won the game. |
|`lose:`    | Indicates you lost. |
|`boost:`   | When you click to boost another player. |
|`boosted:` | When another player has boosted you. |
|`stats:`   | When you click the sign showing your statistics. |
|`leader:`  | When you click the leader board sign. |

## Game mode
You can choose from any of the standard game modes for the play-states when in Boost.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`playing:` | While playing a game. |
|`lost:`    | When you have lost your game but the game is yet to finish. |
|`lobby:`   | When you join the Boost world or server, or return to the main lobby after a game. |
|`build:`   | When an admin switches to build mode with `/boost build`.|

## Lobby behaviour
You can choose whether players can boost themselves in a game lobby while it's queuing, i.e. while they are waiting for their game to start. Players can still only boost other players once the game starts. 

This is a good way for players to practice boosting themselves between platforms if you provide them in your game lobby.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`boost_while_queuing:` | Set `true` to allow boost jumping in the game queuing lobby. |

## Command blocking
Boost can block commands from other plugins for players that are actively playing a game. These settings are under `other_commands:` in [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml).
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`block_while_playing:` | Set `true` to have Boost block commands from other plugins while playing. |
|`allowed_commands:` | List of commands that are allowed while playing when command blocking is enabled. |

## Particles
Boost can optionally show particles for certain events or actions during a game. This file, [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml), contains the default particle configuration. Particles can also be specified on each [boost stick](https://github.com/pmme/Boost/wiki/boostSticks.yml) and those take precedence over these defaults.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`boost:`            | A stream of particles along your line of sight when you click to boost. |
|`hit:`              | A burst of particles above the block that you hit when you click to boost. |
|`boosted:`          | A burst of particles where a player was standing if you boost that player. |

Each particle type has the following configuration settings.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`particle:`         | The name of the particle to spawn.<br/>The names must come from the list in [org.bukkit.Particle](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Particle.html).<br/>Set to `''` to disable spawning that particle. |
|`type:`             | Some particles, e.g. `BLOCK_DUST`, require additional data in the form of `BlockData` or `MaterialData` (depending on your server version).<br/>Specify the data type here if your chosen particle requires it.|
|`number:`           | Specify the number of particles to spawn at each point. |
|`spacing:`          | Only the `boost:` particle makes use of `spacing:`.<br/>Specifies the spacing between points where the particle(s) will be spawned along your line of sight.<br/>The line ends at the first block that you hit or at the game's `target_dist:`, whichever is reached first.|

## Glowing - highlight players
Boost can optionally make a player glow when they click to boost. The aim is to make it a bit easier to find your opponents amongst the platforms in the game arena when they attack. The glow lasts only as long as the `physics:`, `cooldown:` setting.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`glow_after_boost:` | Set `true` to highlight players by the glowing effect after they click to boost. |

## Boss-bar
During periods when an action is delayed, Boost can optionally display the boss-bar. Settings for the color and style of the boss-bar are under the `bar:` node.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
| `color:`           | The color of the boss-bar.<br/>The color must come from the list in [org.bukkit.boss.BarColor](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/boss/BarColor.html) |
| `segments:`        | The number of segments in the boss-bar.<br/>Valid values are: 6, 10, 12, 20 and 0.<br/>0 makes a solid bar.|

### Game start delay boss-bar
Boost has an optional delay time after a game starts before players can boost themselves or others. This allows players to get their bearings in the game arena and plan their opening move. Configuration for the boss-bar during the game start delay is under `game_start_boost_delay:` under the `bar:` node.

## Rewards for winners
The settings under `win_commands:` list the rewards that are issued automatically to the winning players, those who come first, second or third in the rankings for each day, week or month period. If `win_commands:` are configured, the rewards are issued at the same time that the statistics are reset.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`daily:`<br/>`weekly:`<br/>`monthly:` | The time period for the reward category. |
|`first:`<br/>`second:`<br/>`third:` | The rank position for the reward, where `first` is the player at the top of the leader board in the time category.|

Add reward commands under time periods and player rank positions to suit your server. Each time period and rank position can have multiple reward commands if desired. Rewards must be commands that are run with console permissions. There is no configuration for item rewards but you can use commands like `give` to issue item rewards.

Note that there is also the option to specify commands run immediately that a player wins a game. This is described in the `win_commands:` configuration node under `games:`, which is described [below](https://github.com/pmme/Boost/wiki/config.yml/_edit#games).

### Placeholders for `win_commands`
Reward commands support a limited number of placeholders, primarily to issue a reward to a specific player.

| Placeholder        | Meaning                                        |
|--------------------|------------------------------------------------|
|`%player%` | The name of the player that should win the reward. |
|`%uuid%`   | The UUID of the player that should win the reward.<br/>A UUID is a more reliable identifier for a player than their name because their name can be changed.|

Reward commands must work for offline players since the winners may not be online at the time that the rewards are issued.

### Example `win_commands`
The following is a sample configuration to give crate keys from [Crazy Crates](https://www.spigotmc.org/resources/crazy-crates.17599/) as weekly winner rewards.
The example uses crates called Gold, Silver and Bronze and gives virtual keys.

```
win_commands:
  weekly:
    first:
    - 'cc give virtual Gold 1 %player%'
    second:
    - 'cc give virtual Silver 1 %player%'
    third:
    - 'cc give virtual Bronze 1 %player%'
```

## Games
The following sections are in [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml) and relate to Boost game arena configuration. Boost supports multiple game arenas. All games are listed under the main node `games:` with each having its own configuration node with any name you choose to use. 
For example:
```
games:
  Arena1:
    ... configuration for the first game arena.
  Arena2:
    ... configuration for the second game arena.
```

NOTE: The text in the display name (see `name:`) for a game must match the configuration node for that game but may include colour and format codes around or within that name. The two must match if the colour and format codes are stripped away.

| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`name:` | Coloured and formatted name to show for this game. Must match the node name under `games:` if the format codes were stripped away. |
|[`game_type:`](https://github.com/pmme/Boost/wiki/Boost-Game-Types) | Specifies the [type of game play](https://github.com/pmme/Boost/wiki/Boost-Game-Types) and how to win in this Boost game.<br/> `Elimination` - Boost players off their platforms until only you remain. This is the original concept and default.<br/> `Elimination_race` - Race to the top but don't get boosted and fall.<br/> `Race` - Race to the top. Start again if you fall.<br/> `Parkour` - Try to reach the top independently, not racing others.<br/>See [Boost Game Types](https://github.com/pmme/Boost/wiki/Boost-Game-Types) for more information.|
|`ground:` | The Y value at which a falling player will lose this Boost game. There does not need to be a floor at this height. Set to -1 to disable.<br/>Required for [`Elimination` and `Elimination_race` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>Optional for [`Race` and `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types) if `return_to_start_at_ground:` is also used. |
|`ceiling:` | The Y value at which a player will win this Boost game. There does not need to be a platform at this height. Set to -1 to disable.<br/>Required for [`Elimination_race`, `Race` and `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>Not used for [`Elimination` game type](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>This is an alternative to setting a `win_block:` or placing a win-sign. |
|`return_to_start_at_ground:`| Set `true` to have players teleport to the start position if they fall to ground instead of losing.<br/>Optional for [`Race` and `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types) if `ground:` is also used.<br/>Not used for [`Elimination` and `Elimination_race` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).|
|`win_block:`   | The material name of a block that must be clicked to win a game.<br/>Set to an empty string '' to not use a win block.<br/>Optional for [`Elimination_race`, `Race` and `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>This is an alternative to setting `ceiling:` or placing a win-sign.|
|`boost_block:` | The material name of a block that will automatically boost a player when they stand on it. <br/>Set to an empty string '' to not use a boost block type. |
|`target_dist:` | The maximum distance to scan for a block to check for a player to boost above that block. If this is larger than the 3D diagonal of the game arena then boosting works from any distance, but you can reduce the limit so players must get closer. |
|`target_players:` | Set `true` and players can hit opponents directly, in mid-air and through platforms.<br/>Set `false` and players must hit the blocks beneath opponents. |
|`min_players:` | The minimum number of players required for this game to be played. When the minimum number of players have joined the game the queue timer will begin before the game starts to allow other players to join. |
|`max_players:` | The maximum number of players that can join this game. |
|`countdown:` | The countdown time to start the game once at least `min_players:` have joined the game when it is still queuing. |
|`countdown_announce_time:` | Time period where Boost will announce the remaining time until the game starts, e.g. set 10 to announce every 10 seconds. |
|`requires_permission:` | Set `true` to require players to have the specific [`boost.join.<game name>` permission](https://github.com/pmme/Boost/wiki/Permissions) to join this game. <br/>Set `false` to allow any player with the general [`boost.join` permission](https://github.com/pmme/Boost/wiki/Permissions) to join.|
|`auto_queue:` | Set `true` to enable the game to automatically start queuing, which means it will accept players. This is the normal setting. <br/>Set to `false` to prevent automatic queuing and starting, which is useful while building and configuring the game arena. |
|`game_starts:` | World name and coordinates for the position to teleport players when the game starts. <br/>The Y coordinate for each start position must be higher than the `ground:` setting above.<br/>This configuration node has one or more start spawns listed under it. |
|`spread:`     | Radius to disperse players around the `game_start:` position. `spread:` applies only to the game start setting. |
|`game_loss:`  | World name, coordinates and facing direction for the position to teleport players when they lose a game but the game is yet to finish. From here players can view the remainder of the game. |
|`game_lobby:` | World name, coordinates and facing direction for the position to teleport players when they join a game that is queuing. |
|`gui_item:`   | Item or block that you want to use for the "join" button in the GUI. <br/>This overrides the item in the [gui.yml](https://github.com/pmme/Boost/wiki/gui.yml) config to enable each game to use its own item for its join button.|
|`win_commands:`| Commands that are run for the winner of each individual game.<br/>See below for the placeholders you can use in the commands.<br/>Note that there is also the option to specify commands for the top three daily, weekly or monthly ranked players ([see above](https://github.com/pmme/Boost/wiki/config.yml/_edit#rewards-for-winners)).|

### Placeholders for game-specific `win_commands`
Reward commands support a limited number of placeholders, primarily to issue a reward to a specific player.

| Placeholder        | Meaning                                        |
|--------------------|------------------------------------------------|
|`%player%` | The name of the player that should win the reward. |
|`%uuid%`   | The UUID of the player that should win the reward.<br/>A UUID is a more reliable identifier for a player than their name because their name can be changed.|
|`%game%`   | The name of the game the player just won.<br/>This is probably not of much use unless you include a broadcast command or issue a game-named token or key. |

Reward commands must work for offline players since the winners may not be online at the time that the rewards are issued.

