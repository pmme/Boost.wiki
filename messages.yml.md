## Click [messages.yml](https://github.com/pmme/Boost/blob/master/src/messages.yml) to see the default contents.

If you are using [another language](https://github.com/pmme/Boost/wiki/Language-Translation) then you should use a file beginning with a two-character prefix for that language, for example [cn_messages.yml](https://github.com/pmme/Boost/blob/master/src/cn_messages.yml) for Chinese. The language prefix is registered in the [`languages:`](https://github.com/pmme/Boost/wiki/config.yml#languages) setting in [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml).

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
|`enabled:`          | Set `true` to have Boost give players the instruction book.<br/>Set `false` to disable the feature.
|`title:`            | The title of the book. |
|`author:`           | The author of the book. |
|`page1:`, `page2:`, ... | Multi-line text block containing a page of text for the book. You can include as many pages as you require. The `pageN:` configuration nodes must be numbered contiguously and in order. |

### Sign text
Boost responds to clicking on signs for various actions such as joining a game or displaying the leader board. The action depends on the text on the sign. The text must match the configuration values under the configuration node `signs:` or the sign click will be ignored. 

Formatting and letter-case differences in the signs in game are ignored when looking for a match to the signs configuration.

| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`title:`            | The first line of all Boost signs must match this value. |
|`join:`             | Second line text to join a Boost game. <br/>The game must be named on the third line. |
|`leave:`            | Second line text to leave any Boost game. <br/>Any text in the third or fourth line is ignored. |
|`win:`              | Second line text to win a Boost game.<br/>The game must be named on the third line.|
|`status:`           | Second line text to display the status of all boost games. <br/>Any text in the third or fourth line is ignored. |
|`stats:`            | Second line text to display a player's game statistics. <br/>Third line can optionally contain a formatted game arena name.<br/>Any text in the fourth line is ignored. |
|`top:`              | Second line text to display the leader board. <br/>Third line can be a time period for daily, weekly or monthly leader board. <br/>Fourth line can optionally contain a formatted game arena name. |
|`daily:`            | Third line text for the leader board `top:` sign to display the daily leader board. |
|`weekly:`           | Third line text for the leader board `top:` sign to display the weekly leader board. |
|`monthly:`          | Third line text for the leader board `top:` sign to display the monthly leader board. |
|`total:`            | Third line text for the leader board `top:` sign to display the overall leader board. <br/>The leader board sign works this way if the third line is left blank. |

The following pictures show examples of the signs using the configuration below them.

![Example signs 1](https://i.imgur.com/kAyAQl2.png)
![Example signs 2](https://i.imgur.com/JuIeyrJ.png)

```
signs:
  title: '&5&l[Boost]'
  join: '&fClick to join'
  leave: '&fClick to leave'
  status: '&fClick for status'
  stats: '&fYour stats'
  top: '&fLeader board'
  daily: '&fDaily'
  weekly: '&fWeekly'
  monthly: '&fMonthly'
  total: 'All time'
  win: '&fClick to WIN!'
```

Boost signs are easy to create with the `/boost setsign` [command](https://github.com/pmme/Boost/wiki/Commands#sign-text-setting). Face a sign and use the sign type from the list above. For signs that require a game name or time period, add that after the sign type.

For example
* `/boost setsign stats` to create a sign to show a player's game statistics.
* `/boost setsign join Arena1` to create a join sign for a game named Arena1.
* `/boost setsign top weekly` to create a weekly leader board sign.
* `/boost setsign stats Arena2` to create a sign to show a player's game statistics for Arena2.
* `/boost setsign top monthly Arena2` to create a monthly leader board sign for Arena2.
* `/boost setsign win Arena1` to create a win sign for a game named Arena1.

Sign text will be formatted and colored as specified in the entries in the `signs:` configuration section of messages.yml.