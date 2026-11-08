### Effect Type: _Execute Command_

- _Command_, required, command to execute

Using this activatable effect will execute the given command string from the player entity. For convenience, the following flags can be used inside the command string:

- _%playerName%_ game profile name of the executing player
- _%playerUUID%_ uuid of the game profile, useful if spawning owned entities
- _%playerX%_, _%playerY%_, _%playerZ%_, _%playerPos%_ for the position components x y z of the players position, or just all three in a row

same with _%targetName%_, _%targetUUID%_, _%targetX%_, _%targetY%_, _%targetZ%_, _%targetPos%_ for the target of this effects activator (can be the player itself if it's a Self target)

Commands are run with full permissions, but command feedback is not shown in chat. 
For safety against injecting commands with Name Tags, _%playerName%_ and _%targetName%_ only keep letters, numbers, _ and -

Example: "kill %playerName%" to kill the user on activation