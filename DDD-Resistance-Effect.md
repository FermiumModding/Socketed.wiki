### Effect Type: _DDD Resistance_

Added by [DistinctSocketDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions), requires Distinct Damage Descriptions

- _Damage Type_, required, any registered DDD damage type, for example ddd_fire
- _Amount_, required, any float, 0.5 = +50%, negative values reduce resistance

This activatable effect requires the [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) or [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) activator, other activators don't provide the DDD damage calculation it needs.

This effect modifies the defenses of the defender, so the target has to be the defender:

- [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) with target [_Self_](https://github.com/fonnymunkey/Socketed/wiki/Targets): modifies the defending player's resistances, so you can for example add +50% fire damage resistance
- [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) with target [_Other_](https://github.com/fonnymunkey/Socketed/wiki/Targets): modifies the attacked target's resistances, so you can for example reduce the mob's fire resistance by -50%

Example, +50% fire resistance from the hit armor pieces:

```
"Effect Type": "DDD Resistance",
"Damage Type": "ddd_fire",
"Amount": 0.5,
"Activator": {"Activator Type": "DDD Attacked", "Directly Activated": true},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "BODY"
```
