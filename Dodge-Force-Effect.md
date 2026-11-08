### Effect Type: _Dodge Force_

Added by [RLSocketed](https://github.com/Nischhelm/RLSocketed/), requires [Elenai Dodge](https://www.curseforge.com/minecraft/mc-mods/elenai-dodge)

- _Force Multiplier_, required, any float

Using this activatable effect will multiply the force of the player's dodge, making them dodge further (or shorter with a multiplier below 1). Requires the [_Dodge_](https://github.com/fonnymunkey/Socketed/wiki/Dodge-Activator) activator.

Example:

```
"Effect Type": "Dodge Force",
"Force Multiplier": 1.5,
"Activator": {"Activator Type": "Dodge"},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "FEET"
```
