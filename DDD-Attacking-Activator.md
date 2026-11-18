### Activator Type: _DDD Attacking_

Added by [DistinctSocketDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions), requires Distinct Damage Descriptions

- _Directly Activated_, default false

This activator will activate its effects when the gem wielding player attacks a target. The "other" entity is the attacked target.

This activator activates while Distinct Damage Descriptions determines the damage types and gathers the defenses of a hit. It provides that calculation to its effects, which is required by the [_DDD Damage_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Damage-Effect), [_DDD Resistance_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Resistance-Effect), [_DDD Apply Immunity_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Apply-Immunity-Effect) and [_DDD Remove Immunity_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Remove-Immunity-Effect) effects. It only activates these DDD effects, other effects using it never activate.

Like the [_Attacking_](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator) and [_Attacked_](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator) activators, the attacker is the immediate source for melee attacks and the true source for ranged attacks, so attacks of pets don't activate the effects of their owner.

If directly activated is enabled, this activator will only trigger if the gem with the effect using this activator is socketed on the attacking weapon, otherwise the activator will always trigger.

Use target [_Self_](https://github.com/fonnymunkey/Socketed/wiki/Targets) to modify the player's damage, and target [_Other_](https://github.com/fonnymunkey/Socketed/wiki/Targets) to modify the target's resistances and immunities.

Example:

```
"Effect Type": "DDD Resistance",
"Damage Type": "ddd_fire",
"Amount": -0.5,
"Activator": {"Activator Type": "DDD Attacking", "Directly Activated": true},
"Targets": [{"Target Type": "Other"}],
"Equipment Slot Type": "MAINHAND"
```
