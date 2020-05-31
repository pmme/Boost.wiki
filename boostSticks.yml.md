## Click [boostSticks.yml](https://github.com/pmme/Boost/blob/master/src/boostSticks.yml) to see the default contents.

If you are using another language then you should use a file beginning with a two-character prefix for that language, for example [cn_boostSticks.yml](https://github.com/pmme/Boost/blob/master/src/cn_boostSticks.yml) for Chinese. The language prefix is registered in the [`languages:`](https://github.com/pmme/Boost/wiki/config.yml#languages) setting in [config.yml](https://github.com/pmme/Boost/blob/master/src/config.yml).

Boost sticks are the item or tool that you hold that enables the click action in the game. Boost sticks are purely cosmetic. The [boostSticks.yml](https://github.com/pmme/Boost/blob/master/src/boostSticks.yml) configuration file enables you to create your own Boost sticks, translate to another language, and determine how they are given to players when a game starts.

`random:`  
Set `true` to give each player any one of the Boost sticks by random choice by the game.  
Set `false` to give a player the Boost sticks they have permission to get using the [`boost.stick.<stick name>` permission](https://github.com/pmme/Boost/wiki/Permissions). 

`default:`  
Set to the name of the default Boost stick to give a player when they don't have any specific `boost.stick.` permission and `random:` is set to `false`. The value must match one of the nodes under `stick_types:`. `default:` will usually be set to the first in the list under `stick_types:` since later sticks are considered better when checking permissions.

`give_only_best:`
When `random` is set to false and players are given Boost sticks by permission, this option determines if they are given only their 'best' stick or all of sticks that they have permission to get. Boost sticks later in the file are considered "better" when choosing by permission.
Set `true` to give only a player's best stick.
Set `false` to give a player all sticks that they have permission to get.

`stick_types:`  
The various Boost sticks are configured under the `stick_types:` node. Each has a configuration node of its own. In the default file, the first is `wood:`. You can have as many Boost stick configuration entries as you want and you can use any configuration node name for each.

For example, the following is the structure for Boost sticks `wood` and `stone`. `default:` is `false` so sticks are given by permission and the default is `wood`, which is the first entry under `stick_types:`. `stone` would only be given to players with the permission [`boost.stick.stone`](https://github.com/pmme/Boost/wiki/Permissions) unless they also had permission for another stick that came later in the file.
```
boost_sticks:
  random: false
  default: wood
  stick_types:
    wood:
      ...
    stone:
      ...
```

### Individual Boost sticks
Each Boost stick has the following configuration nodes.

| Configuration node | Meaning                                        |
|--------------------|------------------------------------------------|
|`name:`             | Display name for the stick. You can include colour and formatting codes, and use any name you like. |
|`item:`             | Material name for the item or tool to use as this Boost stick. You can try any value from the [Material enum](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). However, some item types may not support clicking in air. |
|`lore:`             | Multi-line text block for the descriptive text that appears when you hover over the stick in your inventory. |


For example, the following is the configuration block for a Boost stick that will be called "Stone Stomper" in game.  
```
    stone:
      name: '&7Stone Stomper'
      item: 'STONE_HOE'
      lore:
      - '&5Boost Stick'
      - '&7Right click to boost players'
```
The configuration node is `stone:`, which is what you would use to set it as the default or to set permission to use it. The item is a stone hoe. The descriptive text when hovering over the stick would read:
```
Boost Stick
Right click to boost players
```