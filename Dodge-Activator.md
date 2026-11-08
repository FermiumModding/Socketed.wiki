### Activator Type: _Dodge_

Added by [RLSocketed](https://github.com/Nischhelm/RLSocketed/), requires [Elenai Dodge](https://www.curseforge.com/minecraft/mc-mods/elenai-dodge)

- no sub options

This activator will activate its effects when the gem wielding player dodges using Elenai Dodge. The is no "other" entity involved.

This activator provides the dodge event to its effects, which is required by the [_Dodge Force_](https://github.com/fonnymunkey/Socketed/wiki/Dodge-Force-Effect) effect.

Example:

```
"Effect Type": "Potion",
"Potion Name": "minecraft:speed",
"Amplifier": 1,
"Duration": 40,
"Activator": {"Activator Type": "Dodge"},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "FEET"
```
