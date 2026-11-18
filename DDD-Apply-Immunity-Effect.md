### Effect Type: _DDD Apply Immunity_

Added by [DistinctSocketDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions), requires Distinct Damage Descriptions

- _Damage Type_, required, any registered DDD damage type, for example ddd_fire

This activatable effect requires the [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) or [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) activator, other activators don't provide the DDD damage calculation it needs.

This effect modifies the defenses of the defender, so the target has to be the defender:

- [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) with target [_Self_](https://github.com/fonnymunkey/Socketed/wiki/Targets): adds an immunity to the damage type to the defending player
- [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) with target [_Other_](https://github.com/fonnymunkey/Socketed/wiki/Targets): adds an immunity to the damage type to the attacked target

Example, poison immunity while the chestplate is equipped:

```
"Effect Type": "DDD Apply Immunity",
"Damage Type": "ddd_poison",
"Activator": {"Activator Type": "DDD Attacked"},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "CHEST"
```
