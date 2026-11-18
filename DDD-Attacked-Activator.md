### Activator Type: _DDD Attacked_

Added by [DistinctSocketDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions), requires Distinct Damage Descriptions

- _Directly Activated_, default false

This activator will activate its effects when the gem wielding player takes damage. The "other" entity is the attacker. Unlike the [_Attacked_](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator) activator, it also activates for damage without a living attacker, for example lava, in which case the player is the "other" entity.

This activator activates while Distinct Damage Descriptions determines the damage types and gathers the defenses of a hit. It provides that calculation to its effects, which is required by the [_DDD Damage_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Damage-Effect), [_DDD Resistance_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Resistance-Effect), [_DDD Apply Immunity_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Apply-Immunity-Effect) and [_DDD Remove Immunity_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Remove-Immunity-Effect) effects. It only activates these DDD effects, other effects using it never activate.

Like the [_Attacking_](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator) and [_Attacked_](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator) activators, the attacker is the immediate source for melee attacks and the true source for ranged attacks, so attacks of pets don't activate the effects of their owner.

If directly activated is enabled, this activator will only trigger if the gem with the effect using this activator is socketed on an armor piece that got hit, otherwise the activator will always trigger. Without FirstAid all armor pieces DDD considers for the hit count as hit. With FirstAid installed, only the armor pieces of the body parts FirstAid actually distributes damage to count. DDD Damage effects can't be directly activated with this activator, since the damage is determined before the hit armor pieces are known.

FirstAid distributes damage in multiple rounds, and the defenses get gathered again for each round, so conditions such as [_Chance_](https://github.com/fonnymunkey/Socketed/wiki/Chance-Condition) roll again for each round.

Use target [_Self_](https://github.com/fonnymunkey/Socketed/wiki/Targets) to modify the player's resistances and immunities, and target [_Other_](https://github.com/fonnymunkey/Socketed/wiki/Targets) to modify the attacker's damage.

Example:

```
"Effect Type": "DDD Resistance",
"Damage Type": "ddd_fire",
"Amount": 0.5,
"Activator": {"Activator Type": "DDD Attacked", "Directly Activated": true},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "BODY"
```
