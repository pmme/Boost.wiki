Add the following permission nodes to your permissions plugin.
If you are not running a permissions plugin then permissions are granted by default as specified in the table.

| Permission node | Granted permission|
|-----------------|-------------------
| boost.join      | Join a Boost game.<br/>Granted to all players by default.|
| boost.cmd       | Use Boost player commands.<br/>Granted to all players by default.|
| boost.status    | Use /boost status command.<br/>Granted to all players by default.|
| boost.admin     | Use Boost admin commands.<br/>Granted to only OP players by default.|
| boost.*         | Grant all Boost permissions.<br/>Granted to only OP players by default.|
| boost.stick.&lt;stick name&gt; | Permission to use the named Boost stick if not using [`random: true` stick choice](https://github.com/pmme/Boost/wiki/boostSticks.yml).<br/>Must be set by a permissions manager. |
| boost.join.&lt;game name&gt; | Permission to join the named game if that game uses [`requires_permission: true`](https://github.com/pmme/Boost/wiki/config.yml#games) in its game config.<br/>Must be set by a permissions manager. |
| boost.bypassblocking | Bypass the command blocking during a game, useful for administrators.<br/>Granted to only OP players by default.|