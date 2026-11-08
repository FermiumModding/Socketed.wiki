### Effect Type: _Cleanse_

- _Cleanse Type_, default HARMFUL, any of HARMFUL, BENEFICIAL, ALL
- _Potion Name_, optional, modid:potionname, overrides Cleanse Type

Using this activatable effect will remove potion effects from the target on activation. Without a potion name, it removes all harmful, all beneficial or all potion effects, depending on the cleanse type. With a potion name, it only removes that one potion effect.

Potion effects that can't be cured with milk are not removed by the cleanse type, but can still be removed by naming them as potion name.

Example clearing harmful effects every 30 seconds passively:

```
"Effect Type": "Cleanse",
"Cleanse Type": "HARMFUL",
"Activator": {"Activator Type": "Passive", "Activation Rate": 600},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "CHEST"
```
