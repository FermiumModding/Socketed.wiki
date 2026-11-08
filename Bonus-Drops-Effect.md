### Effect Type: _Bonus Drops_

- _Rolls_, default 1, any integer of at least 1

Using this activatable effect will roll extra drops, as many times as defined in _Rolls_. Requires the [_Block Break_](https://github.com/fonnymunkey/Socketed/wiki/Block-Break-Activator) or [_Kill_](https://github.com/fonnymunkey/Socketed/wiki/Kill-Activator) activator (or a [_Multi Effect_](https://github.com/fonnymunkey/Socketed/wiki/Multi%E2%80%90Effect-Effect) activated by one of them), it does nothing with any other activator.

- With _Block Break_ and target _Self_, the broken block's drops are dropped again. Fortune and Silk Touch of the main hand tool are respected. Does nothing in creative mode, for blocks with tile entities (like chests or furnaces) or for blocks the tool can't harvest.
- With _Kill_ and target _Other_, the killed entity's loot table is rolled again, using the player's luck. Does nothing if the entity can't drop loot or the doMobLoot gamerule is disabled.

Example, a 10% chance to double ore drops:

```
"Effect Type": "Bonus Drops",
"Rolls": 1,
"Activator": {
	"Activator Type": "Block Break",
	"Directly Activated": true,
	"Condition": {
		"Condition Type": "Multi",
		"Logic Type": "AND",
		"Sub-Conditions": [
			{"Condition Type": "Chance", "Chance": 0.1},
			{"Condition Type": "Block", "Block Filters": [{"Filter Type": "Ore Dictionary", "Ore Dictionary Name": "oreIron"}]}
		]
	}
},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "MAINHAND"
```
