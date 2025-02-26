- Sub-Effects, required, list of at least 2 sub effects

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
	  "Equipment Slot Type": "ALL",
	  "Activator": {"Activator Type": "Multi Effect"},
	  "Targets": [{"Target Type": "Self"}]
	},
	{
	  "Effect Type": "Ignite",
	  "Equipment Slot Type": "ALL",
	  "Duration": "20",
	  "Activator": {"Activator Type": "Multi Effect"},
	  "Targets": [{"Target Type": "Self AOE", "Block Range": 5}]
	}
]
```