Boost provides tab-complete to help with command entry, showing relevant suggestions for each parameter be that a command, a game name or a player name.

# Player commands
The following commands can be used by regular players.
| Command               | Result                               |
|-----------------------|--------------------------------------|
| /boost                | Display Boost command help.|
| /boost join &lt;game&gt;    | Join the named game.|
| /boost leave          | Leave your current game.|
| /boost stats [player] [Daily/Weekly/Monthly] [game] | Display game stats for a player, over the specified time period, for the specified game arena.|
| /boost playersgames [player] [Daily/Weekly/Monthly] | Display the list of games played by a player, including wins, losses and times, over the specified time period.|
| /boost top            | Display leader board.|
| /boost top &lt;game&gt;| Display leader board for the specified game arena.|
| /boost top &lt;Daily/Weekly/Monthly&gt;| Display periodic leader board.|
| /boost top &lt;Daily/Weekly/Monthly&gt; &lt;game&gt;| Display periodic leader board for the specified game arena.|
| /boost status         | Get a list of games and their status.|

# Admin commands
The following command can only be used by players with appropriate [permission](https://github.com/pmme/Boost/wiki/Permissions) or server OP.

## General configuration
| Command                        | Result                                                                   |
|--------------------------------|--------------------------------------------------------------------------|
| /boost language &lt;lang code&gt; | Set and load another supported language by a 2-character language prefix. |
| /boost on                                               | Turn the Boost game and controls on.                                      |
| /boost off                                              | Turn the Boost game and controls off.                                     |
| /boost updateconfig | Update the config files to contain the latest content.<br/>Ensures all config files contain all currently available entries as opposed to generating a fresh new file and copying your own customisation across.|
| /boost reload                                           | End all games, reload config, and re-initialize.                          |
| /boost addgameworld &lt;world&gt;                       | Add a world to be managed by Boost.                          |
| /boost removegameworld &lt;world&gt;                    | Remove world from Boost management.<br/>Returns to normal gamemode.|
| /boost setmainlobby [world x y z]                       | Set the spawn point for the main lobby.<br/>Uses your position if world and coordinates are not supplied.|
| /boost togglelobbyboost                                 | Toggle the ability for players to Boost themselves in a game lobby.|
| /boost addwincommand &lt;daily/weekly/monthly&gt; &lt;first/second/third&gt; | Add a command executed for the period leader board position.|
| /boost removewincommand &lt;daily/weekly/monthly&gt; &lt;first/second/third&gt; &lt;index&gt; | Remove the numbered win command.|
| /boost testwincommands &lt;daily/weekly/monthly&gt; &lt;first/second/third&gt; [player] | Run the win commands as a test.<br/>Runs on you if no player name is supplied.|
| /boost showwincommands | Show the array of commands executed for the leader board positions.|
| /boost setcooldown &lt;milliseconds&gt; | Set the cool down delay in milliseconds between boosts.<br/>0 disables the cool down. |
| /boost setstartdelay &lt;milliseconds&gt; | Set the delay before players can boost after a game starts.<br/>0 disables the start delay.|
| /boost allowcommand &lt;cmd&gt; | Allow players to use the command while playing.|
| /boost blockcommand &lt;cmd&gt; | Stop players using the command while playing.|

## Sign text setting
Boost signs are easy to create with the `/boost setsign` command. Face a sign and enter the command with appropriate options. 

`/boost setsign [signtype] [option/game]`

The `[signtype]` and `[option]` parameter in the command must match one of the values under `signs:` in [messages.yml](https://github.com/pmme/Boost/wiki/messages.yml#sign-text).

| Command                        | Result                                                                   |
|--------------------------------|--------------------------------------------------------------------------|
| /boost setsign join Arena1 | Set the sign text to create a join sign for a game named Arena1.|
| /boost setsign leave | Set the sign text to create a sign to leave your current game (usually while queuing). |
| /boost setsign win Arena1 | Set the sign text to create a sign that players click to win a game named Arena1.<br/>Optional for [`Race`, `Elimination_race` or `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>This is an alternative to setting a ceiling or a win-block.|
| /boost setsign status | Set the sign text to create a sign to show the status of all game arenas. |
| /boost setsign stats | Set the sign text to create a sign to show a player's game statistics.|
| /boost setsign stats Arena1 [Daily/Weekly/Monthly] | Set the sign text to create a sign to show a player's game statistics for Arena1.<br/>Optionally for a specific time period.|
| /boost setsign top | Set the sign text to create an all-time leader board sign. |
| /boost setsign top daily | Set the sign text to create a daily leader board sign. |
| /boost setsign top weekly | Set the sign text to create a weekly leader board sign. |
| /boost setsign top monthly Arena2 | Set the sign text to create a monthly leader board sign for Arena2.|
| /boost setsign top Arena1 | Set the sign text to create an all-time leader board sign for Arena1.|

## Game-specific configuration
The following commands set the [configuration](https://github.com/pmme/Boost/wiki/config.yml) for the game specified in the command, which is stored in [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml).
| Command                        | Result                                                                   |
|--------------------------------|--------------------------------------------------------------------------|
| /boost creategame &lt;game&gt;                          | Create a game configuration.<br/>At this point the game is is not ready but its main configuration is created.|
| /boost deletegame &lt;game&gt; confirm                  | Delete a game configuration.<br/>Must end in 'confirm'.                                        |
| /boost setdisplayname &lt;game&gt; &lt;display name&gt; | Set a display name for the game.<br/>Use & prefix for formats and colours.|
| /boost setgametype &lt;game&gt; &lt;game type&gt;       | Set the type of game play for the game.<br/>The [game type](https://github.com/pmme/Boost/wiki/Boost-Game-Types) should be one of [`Elimination`, `Elimination_race`, `Race` or `Parkour`](https://github.com/pmme/Boost/wiki/Boost-Game-Types).|
| /boost setground &lt;game&gt; [yPos]                    | Set a losing ground level.<br/>Uses your position if yPos is not supplied.<br/>Set to -1 to disable.<br/>Required for [`Elimination` and `Elimination_race` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>Optional for [`Race` and `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types). |
| /boost setceiling &lt;game&gt; [yPos]                   | Set a winning ceiling level.<br/>Uses your position if yPos is not supplied.<br/>Set to -1 to disable.<br/>Required for [`Elimination_race`, `Race` and `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>Not used for [`Elimination` game type](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>This is an alternative to setting a win-block or placing a win-sign.|
| /boost setstart &lt;game&gt; &lt;startNode&gt; [world x y z]  | Set the named start spawn position.<br/>Uses your position if world and coordinates are not supplied.|
| /boost deletestart &lt;game&gt; &lt;startNode&gt;       | Delete the named start spawn.|
| /boost setlobby &lt;game&gt; [world x y z]              | Set the lobby spawn position.<br/>Uses your position if world and coordinates are not supplied.|
| /boost setloss &lt;game&gt; [world x y z]               | Set the spawn position on losing.<br/>Uses your position if world and coordinates are not supplied.|
| /boost testtp &lt;game&gt; &lt;lobby/loss&gt;           | Test your configuration by teleporting yourself to the lobby or loss spawn of the named game.|
| /boost testtp &lt;game&gt; &lt;start&gt; &lt;startNode&gt; | Test your configuration by teleporting yourself to the named start spawn.|
| /boost setspread &lt;game&gt; &lt;startNode&gt; &lt;spread&gt; | Set the player spread at start at the named start spawn.|
| /boost setreturn &lt;game&gt; &lt;on/off&gt;            | Set that players teleport to the start position instead of losing when falling to ground.<br/>Optional for [`Race` and `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>Not used for [`Elimination` and `Elimination_race` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).|
| /boost setwinblock &lt;game&gt;                         | Set that players will win the named game if they click the type of block that you are holding.<br/>Run the command while holding nothing to disable clicking a block to win.<br/>Optional for [`Race`, `Elimination_race` or `Parkour` game types](https://github.com/pmme/Boost/wiki/Boost-Game-Types).<br/>This is an alternative to setting a ceiling or placing a win-sign.|
| /boost setboostblock &lt;game&gt;                       | Set that players will get boosted when stepping on the type of block you are holding.<br/>Run the command while holding nothing to disable.|
| /boost setguiitem &lt;game&gt;                          | Set the item to show in the GUI to join the game to the item you are holding.<br/>Sets the main item to open the GUI if you don't specify a game name.|
| /boost setminplayers &lt;game&gt; &lt;min&gt;           | Set the minimum player count required to start the game.|
| /boost setmaxplayers &lt;game&gt; &lt;max&gt;           | Set the maximum player count allowed in the game.<br/>Set to 0 for no maximum number in the game.|
| /boost setcountdown &lt;game&gt; &lt;time&gt;           | Set the queuing countdown before the game starts in seconds.|
| /boost setannouncement &lt;game&gt; &lt;time&gt;        | Set the time period between announcements of the current countdown.|
| /boost autoqueue &lt;game&gt; &lt;on/off&gt;            | Turn automatic queuing ON or OFF for the game.<br/>You should enable this once you have finished configuring this game and it's ready for players.<br/>[`Parkour`](https://github.com/pmme/Boost/wiki/Boost-Game-Types) type games will start rather than queue.|
| /boost addwincommand &lt;game&gt; | Add a command executed for the winner.|
| /boost removewincommand &lt;game&gt; &lt;index&gt; | Remove the numbered win command.|
| /boost testwincommands &lt;game&gt; [player] | Run the win commands as a test.<br/>Runs on you if no player name is supplied.|
| /boost showwincommands &lt;game&gt; | Show the array of commands executed for the winner.|
| /boost requirespermission &lt;game&gt; &lt;true/false&gt;| Set `true` to require players to have the specific [`boost.join.<game name>` permission](https://github.com/pmme/Boost/wiki/Permissions) to join this game.<br/>Set `false` to allow any player with the general [`boost.join` permission](https://github.com/pmme/Boost/wiki/Permissions) to join.|
| /boost showgameconfig &lt;game&gt; | Show the game configuration values from the config file in the game chat. |
| /boost targetplayers &lt;game&gt; &lt;on/off&gt;         | Turn direct targeting of players ON or OFF for the game.<br/>If turned OFF then you must click the blocks beneath an opponent, cannot hit players in mid-air and cannot hit through platforms.<br/>If turned ON then you can directly hit players, even in mid-air and even through platforms.|


## Game management
| Command                        | Result                                                                   |
|--------------------------------|--------------------------------------------------------------------------|
| /boost queue &lt;game&gt;                               | Start queuing the named game so players can join. This is used during design to begin a one-off game session.<br/>During normal operation games are set to autoqueue, so this command is not required.<br/>You can use this command if you want to actively control the game players can join for a live stream or similar.|
| /boost queue *                                          | Start all games queuing. |
| /boost start &lt;game&gt;                               | Force-start the named game.                                               |
| /boost end *                                            | Force-end all games.                                                      |
| /boost end &lt;game&gt;                                 | Force-end the named game.                                                 |
| /boost stop *                                           | Force-stop all games without re-queuing.                                  |
| /boost stop &lt;game&gt;                                | Force-stop the game, no re-queuing.                                       |
| /boost cleargames                                       | End and unload all games. Needs a reload after this.                      |

## Player and statistics management
| Command                        | Result                                                                   |
|--------------------------------|--------------------------------------------------------------------------|
| /boost gamestats [Daily/Weekly/Monthly]                 | Display game play statistics for each game arena.<br/>Use this to assess game arena popularity.|
| /boost delstats *                                       | Delete all game stats for all players.                                    |
| /boost delstats * &lt;game&gt;                          | Delete all game stats for all players for the specified game arena.       |
| /boost delstats &lt;player&gt;                          | Delete game stats for player.                                             |
| /boost delstats &lt;player&gt; &lt;game&gt;             | Delete game stats for player for the specified game arena.                |
| /boost build [player]                                   | Enable building for player or self (to modify arenas).                            |
| /boost nobuild [player]                                 | Turn off building for player or self (to return to playing after building).       |

Parameters enclosed in &lt; &gt; are required.
Parameters enclosed in [ ] are optional.