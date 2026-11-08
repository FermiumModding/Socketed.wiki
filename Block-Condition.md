### Condition Type: _Block_

- _Block Filters_, required, list of at least one [Filter](https://github.com/fonnymunkey/Socketed/wiki/Filters)

This condition checks the block involved in the activation, for example the broken block of the [_Block Break_](https://github.com/fonnymunkey/Socketed/wiki/Block-Break-Activator) activator. It succeeds if the block (as an item) matches any of the given filters, using the same filters as [gem types](https://github.com/fonnymunkey/Socketed/wiki/Gem-Types). Invalid filters are discarded.

Requires an activator that provides a block event, otherwise it will always fail.

Example:

```
"Condition": {
	"Condition Type": "Block",
	"Block Filters": [
		{"Filter Type": "Ore Dictionary", "Ore Dictionary Name": "logWood"},
		{"Filter Type": "Item", "Item Name": "minecraft:pumpkin"}
	]
}
```
