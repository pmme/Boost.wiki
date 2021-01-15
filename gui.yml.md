## Click [gui.yml](https://github.com/pmme/Boost/blob/main/src/gui.yml) to see the default contents.

If you are using another language then you should use a file beginning with a two-character prefix for that language, for example [cn_gui.yml](https://github.com/pmme/Boost/blob/master/src/cn_gui.yml) for Chinese. The language prefix is registered in the [`languages:`](https://github.com/pmme/Boost/wiki/config.yml#languages) setting in [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml).

Within this file is the configuration for the in-game GUI that shows as an inventory. The [gui.yml](https://github.com/pmme/Boost/blob/main/src/gui.yml) configuration file enables you to enable or disable the whole GUI menu or individual 'buttons' in the GUI, change the text on the buttons, and change the item shown for each button.

### GUI buttons:

| Button | Function |
|--------|----------|
|`main:` | This is the not one of the buttons _in_ the GUI but instead the item in your inventory that you right click to open the GUI. |
|`join:` | Button to join a Boost game. There will be one button for each game that is open to be joined. <br/>Each individual game can override the `item:` for its join button by setting `gui_item:` in the [game's configuration](https://github.com/pmme/Boost/wiki/config.yml). <br/>The join button has extra options for place holders in its `name:` and `lore:` text. |
|`leave:`| Button to leave any game and return to the main lobby. |
|`stats:`| Display your game play statistics. |
|`top_total:`| Display the overall leaderboard.|
|`top_monthly:`| Display the monthly leaderboard.|
|`top_weekly:`| Display the weekly leaderboard.|
|`top_daily:`| Display the daily leaderboard.|
|`fill:`| This is not actually a button but a filler for all slots without a button.<br/>By default this is disabled so there is no fill item and unused slots are simply empty.|

### GUI button configuration:
Each individual button has the following confugration nodes.

| Configuration node | Meaning |
|--------------------|---------|
|`enabled:` | Set `true` to have the button appear in the GUI. <br/>For `main:` this enables or disables the entire GUI.|
|`item:` | Material name for the item or block to appear for this button in the GUI.<br/>You can use any value from [Material enum](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html).|
|`name:` | Display name for the button when you hover over the button in the GUI. <br/>You can include colour and formatting codes, and use any name you like. <br/>The `join:` button has place holders you can use in its name. |
|`lore:` | Multi-line text block for the descriptive text that appears when you hover over the button in the GUI.<br/>You can include colour and formatting codes. <br/>The `join:` button has place holders you can use in its lore text.|
|`row:`  | The row that the button should appear on.|
|`col:`  | The column that the button should appear in, 1-9.<br/>Specifically for the `join:` button when there are multiple games:<br/>5 will centre the game buttons<br/>9 will align game buttons to the right side<br/>Any other number will fill from that position towards the right|

In the default file the button for the Daily Leaderboard, `top_daily:` is not enabled.

If you use an incorrect `item:` value then you will get an error in your console log and the button will appear as cobblestone.

#### Join button place holders:
The `join:` button configuration can use place holders in its `name:` or `lore:` text that fetch values from the game. Do not modify any text between % characters. 

| Place holder       | Meaning                                        |
|--------------------|------------------------------------------------|
|`%game%`            | Display name of the game. Comes from the name: setting from the configuration for that game. |
|`%players%`         | Number of players currently queuing for the game. |
|`%min%`             | Minimum number of players required for the game to start. |
|`%max%`             | Maximum number of players allowed in the game. |

In the default file the `join:` button makes use of the `%players%` and `%min%` place holders in its `lore:`.
