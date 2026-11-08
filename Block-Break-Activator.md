### Activator Type: _Block Break_

- _Directly Activated_, default false

This activator will activate its effects when the gem wielding player breaks a block. There is no "other" entity involved.

If directly activated is enabled, this activator will only trigger if the gem is socketed on the tool breaking the block (mainhand), otherwise the activator will trigger in any slot.

This activator provides the block break event to its effects, so [_Cancel Event_](https://github.com/fonnymunkey/Socketed/wiki/Cancel-Event-Effect) can be used to prevent the block from breaking, and the [_Block_](https://github.com/fonnymunkey/Socketed/wiki/Block-Condition) condition can check which block was broken. Can be used with [_Bonus Drops_](https://github.com/fonnymunkey/Socketed/wiki/Bonus-Drops-Effect) to drop the block's drops again.

Example:

```
"Activator": {
	"Activator Type": "Block Break",
	"Directly Activated": true,
	"Condition": {
		"Condition Type": "Block",
		"Block Filters": [{"Filter Type": "Ore Dictionary", "Ore Dictionary Name": "oreDiamond"}]
	}
}
```
