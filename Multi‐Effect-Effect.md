### Effect Type: _Multi Effect_

- _Sub-Effects_, required, list of at least 2 sub effects

Using this activatable effect allows to apply multiple activatable effects on activation. Requires all sub effects to use the _[Multi Effect](https://github.com/fonnymunkey/Socketed/wiki/Multi-Effect-Activator)_ activator and slot type ALL.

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
	  "Effect Type": "Ignite",
	  "Duration": "20",
	  "Targets": [{"Target Type": "Self AOE", "Block Range": 5}],
	  "Equipment Slot Type": "ALL",
	  "Activator": {"Activator Type": "Multi Effect"}
	}
]
```