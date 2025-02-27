### Effect Type: _Undying Totem_

Using this activatable effect will recreate the effects of a Totem of Undying on the target on activation. This means setting health to 1, clearing potion effects, applying Regeneration 2 (duration 45 secs) and Absorption 2 (duration 5 secs).

Semi-Requires [_Death Totem Check_](https://github.com/fonnymunkey/Socketed/wiki/Death-Totem-Check-Activator) Activator. It will work without it, but will not protect against death then but only apply the described effects to the target.

In order to cancel the death like an actual totem, this effect needs to be paired with a [_Cancel Event_ Effect](https://github.com/fonnymunkey/Socketed/wiki/Cancel-Event-Effect) as a [_Multi Effect_](https://github.com/fonnymunkey/Socketed/wiki/Multi%E2%80%90Effect-Effect).

Example:

```
"Effect Type": "Multi Effect",
"Activator": {"Activator Type": "Death Totem Check"},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "OFFHAND",
"Sub-Effects": [
	{
	  "Effect Type": "Undying Totem",
	  "Targets": [{"Target Type": "Self"}],
	  "Equipment Slot Type": "ALL",
	  "Activator": {"Activator Type": "Multi Effect"}
	},
	{
	  "Effect Type": "Cancel Event",
	  "Targets": [{"Target Type": "Self"}],
	  "Equipment Slot Type": "ALL",
	  "Activator": {"Activator Type": "Multi Effect"}
	}
]
```