- _Potion Name_, required, modid:potionname
- _Amplifier_, required, any integer
- _Duration_, required, any integer

Using this activatable effect will apply a potion effect with the specified amplifier (potion level minus 1) and duration (in ticks) on the target on activation.

Example:

```
"Effect Type": "Potion",
"Potion Name": "minecraft:slowness",
"Amplifier": 0,
"Duration": 200,
"Activator": {
	"Activation Rate": 199,
	"Activator Type": "Passive"
},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "BODY"
```