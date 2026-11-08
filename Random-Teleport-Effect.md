### Effect Type: _Random Teleport_

- _Range_, default 8, any integer above 0, in blocks

Using this activatable effect will teleport the target to a random safe position within the given range in each direction, the same way eating a chorus fruit does (which has a range of 8).

Example, teleporting away when getting low on health:

```
"Effect Type": "Random Teleport",
"Range": 16,
"Activator": {
	"Activator Type": "Attacked",
	"Condition": {"Condition Type": "Health Percent", "Health Percent": 0.2, "Comparison Type": "LESS", "Check For Player": true}
},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "CHEST"
```
