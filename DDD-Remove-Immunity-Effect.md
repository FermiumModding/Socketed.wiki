### Effect Type: _DDD Remove Immunity_

Added by [DistinctSocketDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions), requires Distinct Damage Descriptions

- _Damage Type_, required, any registered DDD damage type, for example ddd_fire

This activatable effect requires the [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) or [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) activator, other activators don't provide the DDD damage calculation it needs.

This effect modifies the defenses of the defender, so the target has to be the defender:

- [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) with target [_Other_](https://github.com/fonnymunkey/Socketed/wiki/Targets): removes the immunity to the damage type from the attacked target, so you can for example remove a mob's fire immunity
- [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) with target [_Self_](https://github.com/fonnymunkey/Socketed/wiki/Targets): removes the immunity to the damage type from the defending player

Example, ignoring fire immunity of the hit mob:

```
"Effect Type": "DDD Remove Immunity",
"Damage Type": "ddd_fire",
"Activator": {"Activator Type": "DDD Attacking", "Directly Activated": true},
"Targets": [{"Target Type": "Other"}],
"Equipment Slot Type": "MAINHAND"
```
