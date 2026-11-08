### Activator Type: _Fall_

- _Minimum Distance_, default 3.0, any positive float, in blocks

This activator will activate its effects when the gem wielding player lands after falling at least the minimum distance (via LivingFallEvent). There is no "other" entity involved.

The default of 3 blocks is the distance at which vanilla fall damage starts.

This activator provides the fall event to its effects, so [_Cancel Event_](https://github.com/fonnymunkey/Socketed/wiki/Cancel-Event-Effect) can be used to cancel the fall, preventing fall damage.

Example, damaging and knocking back nearby entities when landing from a high fall:

```
"Effect Type": "Multi Effect",
"Activator": {"Activator Type": "Fall", "Minimum Distance": 8},
"Targets": [{"Target Type": "Self AOE", "Block Range": 4}],
"Equipment Slot Type": "FEET",
"Sub-Effects": [
	{
	  "Effect Type": "Damage",
	  "Amount": 6,
	  "Targets": [{"Target Type": "Self AOE", "Block Range": 4}],
	  "Equipment Slot Type": "ALL",
	  "Activator": {"Activator Type": "Multi Effect"}
	},
	{
	  "Effect Type": "Knockback",
	  "Strength": 1,
	  "Targets": [{"Target Type": "Self AOE", "Block Range": 4}],
	  "Equipment Slot Type": "ALL",
	  "Activator": {"Activator Type": "Multi Effect"}
	}
]
```
