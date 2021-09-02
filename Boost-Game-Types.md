Boost provides the ability to run four main game types, all of which are still based on the overall platform jumping concept.

The game type is set in each [game arena configuration](https://github.com/pmme/Boost/wiki/config.yml#games) in the `game_type:` setting.<br/>
Each game arena can run a different Boost game type. 

# Elimination
PvP mode where you eliminate all of the other players in your current game.<br/>
Players are eliminated if they fall, or are boosted and fall, and miss all of the platforms.<br/>
The last player remaining is the winner.<br/>
This was the original game concept at the invention of Boost.

This game type requires a [`ground:`](https://github.com/pmme/Boost/wiki/config.yml#games) setting in the game configuration.<br/>
You can use the [`/boost setground <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) command to set the ground level in game.

# Elimination_Race
PvP mode where you can eliminate all of the other players in your game while at the same time racing to reach the top, or a designated block or sign.<br/>
A player wins by either eliminating all others, or by being first to reach the top, block or sign. Two ways to win.

This game type requires a [`ground:`](https://github.com/pmme/Boost/wiki/config.yml#games) setting in the game configuration for the elimination aspect of the game.<br/>
You can use the [`/boost setground <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) command to set the ground level in game.

This game type requires either a [`ceiling:`](https://github.com/pmme/Boost/wiki/config.yml#games) or [`win_block:`](https://github.com/pmme/Boost/wiki/config.yml#games) setting in the game configuration, or a [win sign](https://github.com/pmme/Boost/wiki/messages.yml#sign-text) for the race aspect of the game.<br/>
You can use the [`/boost setceiling <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) to set the ceiling height to win at.<br/>
You can use the [`/boost setwinblock <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) to set a block type to click to win.<br/>
You can use the [`/boost setsign win <game>`](https://github.com/pmme/Boost/wiki/Commands#sign-text-setting) command to set sign text to click to win.<br/>
You can use one, two or all three of the race win methods in one game arena.

# Race
Competitive race to reach the top of the game arena, or a designated block or sign.<br/>
Players cannot be eliminated; just start climbing again if you fall. The first player to reach the top, block or sign is the winner.

This game type requires either a [`ceiling:`](https://github.com/pmme/Boost/wiki/config.yml#games) or [`win_block:`](https://github.com/pmme/Boost/wiki/config.yml#games) setting in the game configuration, or a [win sign](https://github.com/pmme/Boost/wiki/messages.yml#sign-text).<br/>
You can use the [`/boost setceiling <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) to set the ceiling height to win at.<br/>
You can use the [`/boost setwinblock <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) to set a block type to click to win.<br/>
You can use the [`/boost setsign win <game>`](https://github.com/pmme/Boost/wiki/Commands#sign-text-setting) command to set sign text to click to win.<br/>
You can use one, two or all three of the win methods in one game arena.

You can optionally add a [`ground:`](https://github.com/pmme/Boost/wiki/config.yml#games) setting at which players should re-set to the start position. To add this feature you must also enable [`return_to_start_at_ground:`](https://github.com/pmme/Boost/wiki/config.yml#games).<br/>
You can use the [`/boost setground <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) command to set the ground level in game.<br/>
You can use the [`/boost setreturn <game> on`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) command to enable the feature to return to the start position.

# Parkour
Non-competitive mode where you attempt to reach the top of the game arena, or a designated block or sign in the fastest time.<br/>
Players can boost themselves but not other players.

This game type requires either a [`ceiling:`](https://github.com/pmme/Boost/wiki/config.yml#games) or [`win_block:`](https://github.com/pmme/Boost/wiki/config.yml#games) setting in the game configuration, or a [win sign](https://github.com/pmme/Boost/wiki/messages.yml#sign-text).<br/>
You can use the [`/boost setceiling <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) to set the ceiling height to win at.<br/>
You can use the [`/boost setwinblock <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) to set a block type to click to win.<br/>
You can use the [`/boost setsign win <game>`](https://github.com/pmme/Boost/wiki/Commands#sign-text-setting) command to set sign text to click to win.<br/>
You can use one, two or all three of the win methods in one game arena.

You can optionally add a [`ground:`](https://github.com/pmme/Boost/wiki/config.yml#games) setting at which players should re-set to the start position. To add this feature you must also enable [`return_to_start_at_ground:`](https://github.com/pmme/Boost/wiki/config.yml#games).<br/>
You can use the [`/boost setground <game>`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) command to set the ground level in game.<br/>
You can use the [`/boost setreturn <game> on`](https://github.com/pmme/Boost/wiki/Commands#game-specific-configuration) command to enable the feature to return to the start position.

## Parkour versus Race

Race is a competition between the group of players that queued for the game until one is the winner.<br/>
Parkour mode runs continuously and players can join while other players are already in the game.

