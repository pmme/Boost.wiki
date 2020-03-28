# Commands

## Player commands
The following commands can be used by regular players.
| Command               | Result                               |
|-----------------------|--------------------------------------|
| /boost                | Display Boost command help           |
| /boost join <game>    | Join the named game                  |
| /boost leave          | Leave your current game              |
| /boost stats <player> | Display game stats for player        |
| /boost top            | Display leader board                 |
| /boost status         | Get a list of games and their status |

## Admin commands
The following command can only be used by players with appropriate permission or server OP.
| Command                        | Result                                                                   |
|--------------------------------|--------------------------------------------------------------------------|
| /boost creategame <game>       | Create a game configuration                                              |
| /boost setground <game> [yPos] | Set the losing ground level. Uses your position if yPos is not supplied  |
| /boost setstart <game>         | Set the start spawn position                                             |
| /boost setlobby <game>         | Set the lobby spawn position                                             |
| /boost setloss <game>          | Set the spawn position on losing                                         |
| /boost setspread <game>        | Set the player spread at start                                           |
| /boost queue <game>            | Start queuing the named game                                             |
| /boost start <game>            | Force-start the named game                                               |
| /boost end *                   | Force-end all games                                                      |
| /boost end <game>              | Force-end the named game                                                 |
| /boost stop *                  | Force-stop all games without re-queuing                                  |
| /boost stop <game>             | Force-stop the game, no re-queuing                                       |
| /boost cleargames              | End and unload all games                                                 |
| /boost delstats *              | Delete all game stats for all players                                    |
| /boost delstats                | Delete game stats for player                                             |
| /boost reload                  | End all games, reload config, and re-initialise                          |
| /boost build <player>          | Enable building for player (to modify arenas)                            |
| /boost nobuild <player>        | Turn off building for player (to return to playing after building)       |
| /boost on                      | Turn the Boost game and controls on                                      |
| /boost off                     | Turn the Boost game and controls off                                     |