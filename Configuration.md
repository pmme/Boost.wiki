The following describes each Boost configuration setting.

# [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml)
Click the filename above to see the default contents.

### Languages
Boost comes with multiple languages. You can add your own by providing files with a prefix and adding the prefix to `languages:`.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`languages:` | List languages that can be used. Each is actually the 2 char prefix for the files for that language. |
|`language:` | Currently selected language. Use `language: en` for English, which loads the files with no prefix. |

### Physics
Physics settings control the movement of players when they are boosted (successfully hit or targetted by a boost stick). There are separate horizontal settings for hitting the block they stand on versus hitting the actual player.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`vertical_velocity:` | Speed with which a player is thrown into the air when boosted. |
|`min_horizontal_velocity:` `max_horizontal_velocity:` | Minimum and maximum speed a player is thrown away from you if you hit them. Scaled by your distance from them when you hit. |
|`block_hit_horizontal_velocity:` | Speed a player is thrown away from you if you hit the block they're standing on. |
|`target_box_width:` `target_box_height:` | Width and height of the box to check above the block you hit for a player to Boost. Larger box width makes it easier to target players from a distance. |

### Database
Player win, loss and games played statistics are stored in a database for display via the leader board commands or signs. You can choose between using an existing MySQL server, which requires extra configuration, or a SQLite local database file, which requires no further configuration.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`SQLite:` | Set `true` for a local database with no configuration required.  Set `false` for MySQL, which requires `sql:` parameters. |
|`host:` `port:` | IP address and port for your MySQL server. `SQLite:` must be `false`. |
|`database:` | Name to use for the statistics database for Boost. |
|`user:` `password:` | Username and password required to connect to your MySQL server. The login name must have permission to create a new database. |

### World naming
Listing one or more worlds here will limit Boost to working in only those worlds, enabling you to have other game modes or minigames in other worlds, e.g. Survival.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`boost_worlds:` | List of the world names in which the Boost plugin will operate. If this setting is blank Boost will work in all worlds.  If you have provided a specific world but Boost blocks building in your main world, check this setting. |

### Main lobby
Upon joining a Boost world or server, players are teleported to the main lobby.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`world:` | Name of the world for the main lobby spawn point. |
|`x:` `y:` `z:` | Coordinates of the main lobby spawn point for players joining the world or server. |
|`yaw:` | Direction to face when teleported to the main lobby spawn point. |

### Sounds
Set the sounds made for specific events or actions in Boost.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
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

### Game mode
You can choose from any of the standard game modes for the three play-states when in Boost.
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`playing:` | While playing a game. |
|`lost:`    | When you have lost your game but the game is yet to finish. |
|`lobby:`   | When you join the Boost world or server, or return to the main lobby after a game. |

## Games
The following sections are in [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml) and relate to Boost game arena configuration. Boost supports multiple game arenas. All games are listed under the main node `games:` with each having its own configuration node with any name you choose to use. 

NOTE: The display name for a game must match the configuration node but may include colour and format codes around or within that name. The two must match if the colour and format codes were stripped away.
 
For example:
```
games:
  Arena1:
    ... configuration for the first game arena.
  Arena2:
    ... configuration for the second game arena.
```
| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`name:` | Coloured and formatted name to show for this game. Must match the node name under `games:` if the format codes were stripped away. |
|`ground:` | The Y value at which a falling player will lose this Boost game. There does not need to be a floor at this height. |
|`target_dist:` | The maximum distance to scan for a block to check for a player to boost above that block. If this is larger than the 3D diagonal of the game arena then boosting works from any distance, but you can reduce the limit so players must get closer. |
|`min_players:` | The minimum number of players required for this game to be played. When the minimum number of players have joined the game the queue timer will begin before the game starts to allow other players to join. |
|`max_players:` | The maximum number of players that can join this game. |
|`countdown:` | The countdown time to start the game once at least `min_players:` have joined the game when it is still queuing. |
|`countdown_announce_time:` | Time period where Boost will announce the remaining time until the game starts, e.g. set 10 to announce every 10 seconds. |
|`auto_queue:` | Set `true` to enable the game to automatically start queuing, which means it will accept players. This is the normal setting. Set to `false` to prevent automatic queuing and starting, which is useful while building and configuring the game arena. |
|`game_start:` | World name and coordinates for the position to teleport players when the game starts. The Y coordinate for this start position must be higher than the `ground:` setting above. |
|`spread:`     | Radius to disperse players around the `game_start:` position. `spread:` applies only to the game start setting. |
|`game_loss:`  | World name, coordinates and facing direction for the position to teleport players when they lose a game but the game is yet to finish. From here players can view the remainder of the game. |
|`game_lobby:` | World name, coordinates and facing direction for the position to teleport players when they join a game that is queuing. |


# [messages.yml](https://github.com/pmme/Boost/blob/master/src/messages.yml)
Click the filename above to see the default contents.

The text in this file can be modified, coloured and formatted as you require. It can also be translated into another language. Messages can contain colour and text formatting with the `&` prefix.

Do not modify any text between % characters. These are place holders for values displayed in messages such as a game name, player name or other value. Only the place holders in the default messages will be expected and replaced. You cannot add a place holder to a message if the default for that message does not use that place holder. You can move a place holder to any position in the line or even omit it entirely.

| Place holder       | Meaning                                        |
|--------------------|------------------------------------------------|
|`%gameconfig%`      | Node-name in `games:` under which a single game is configured. |
|`%game%`            | Display name of the game. Comes from the `name:` setting from the configuration for that game. |
|`%player%`          | Display name (or nick) of the player mentioned in the message. |
|`%time%`            | Time value that is to be displayed in the message, for example time remaining until a game starts. |
|`%world%`           | World name that is to be displayed in the message. |
|`%wins%`            | Number of times the player has won a game. |
|`%losses%`          | Number of times the player has lost a game. |
|`%games%`           | Number of games the player has played. |
|`%rank%`            | Overall rank of the player based on total wins. |
|`%count%`           | Numeric value that depends on the context of the message. Usually number of players or a countdown time value. |
|`%y%`               | Y or vertical coordinate value. |
|`%spread%`          | Spread radius set under the `game_start:` setting for a game. |

### Individual messages
The upper part of [messages.yml](https://github.com/pmme/Boost/blob/master/src/messages.yml) contains individual messages that are sent to players at various events, as confirmation for commands, or as error messages. 

### Player statistics
`player_stats:` contains a multi-line text block that the `/boost stats` command displays in the chat to show a player's game statistics.
    
### Command help for users
`command_usage_user:` contains a multi-line text block showing Boost command help for players with player permissions.
    
### Command help for administrators
`command_usage_admin:` contains a multi-line text block showing Boost command help for players with administrative permissions.

### Instruction book text
`instructions:` contains configuration to create an instruction book given to players.

| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`title:`            | The title of the book. |
|`author:`           | The author of the book. |
|`page1:`, `page2:`, ... | Multi-line text block containing a page of text for the book. You can include as many pages as you require. The `pageN:` configuration nodes must be numbered contiguously and in order. |

### Sign text
Boost responds to clicking on signs for various actions such as joining a game or displaying the leader board. The action depends on the text on the sign. The text must match the configuration values under the configuration node `signs:` or the sign click will be ignored. Formatting and letter-case differences in the signs in game are ignored when looking for a match to the signs configuration.

| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`title:`            | The first line of all Boost signs must match this value. |
|`join:`             | Second line text to join a Boost game. The game must be named on the third line. |
|`leave:`            | Second line text to leave any Boost game. Any text in the third or fourth line is ignored. |
|`status:`           | Second line text to display the status of all boost games. Any text in the third or fourth line is ignored. |
|`stats:`            | Second line text to display a player's game statistics. Any text in the third or fourth line is ignored. |
|`top:`              | Second line text to display the leader board. Can be followed by a time period for daily, weekly or monthly leader board. Any text on the fourth line is ignored. |
|`daily:`            | Third line text for the leader board `top:` sign to display the daily leader board. |
|`weekly:`           | Third line text for the leader board `top:` sign to display the weekly leader board. |
|`monthly:`          | Third line text for the leader board `top:` sign to display the monthly leader board. |
|`total:`            | Third line text for the leader board `top:` sign to display the overall leader board. The leader board sign works this way if the third line is left blank. |

The following pictures show examples of the signs using the configuration below them.

![Example signs 1](https://i.imgur.com/kAyAQl2.png)
![Example signs 2](https://i.imgur.com/JuIeyrJ.png)

```
signs:
  title: '[Boost]'
  join: 'Click to join'
  leave: 'Click to leave'
  status: 'Click for status'
  stats: 'Your stats'
  top: 'Leader board'
  daily: 'Daily'
  weekly: 'Weekly'
  monthly: 'Monthly'
  total: 'All time'
```

# [boostSticks.yml](https://github.com/pmme/Boost/blob/master/src/boostSticks.yml)
Click the filename above to see the default contents.


