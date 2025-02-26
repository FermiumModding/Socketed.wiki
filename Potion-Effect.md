### Effect Type: _Potion_

- _Potion Name_, required, modid:potionname
- _Amplifier_, required, any integer
- _Duration_, required, any integer

Using this activatable effect will apply a potion effect with the specified amplifier (potion level minus 1) and duration (in ticks) on the target on activation.

Example:

```
"Effect Type": "Potion",
"Potion Name": "minecraft:strength",
"Amplifier": 0,
"Duration": 200,
"Activator": { "Activator Type": "Passive", "Activation Rate": 199 },
"Targets": [{ "Target Type": "Self" }],
"Equipment Slot Type": "BODY"
```