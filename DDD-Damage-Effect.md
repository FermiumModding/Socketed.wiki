### Effect Type: _DDD Damage_

Added by [DistinctSocketDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions), requires Distinct Damage Descriptions

- _Damage Type_, required, any registered DDD damage type, for example ddd_fire
- _Amount_, required, see Operation
- _Operation_, default ADD, any of ADD, MULTIPLY_EXTRA, CONVERT, MULTIPLY_TYPE

This activatable effect requires the [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) or [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) activator, other activators don't provide the DDD damage calculation it needs.

This effect modifies the damage of the attacker, so the target has to be the attacker:

- [_DDD Attacking_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator) with target [_Self_](https://github.com/fonnymunkey/Socketed/wiki/Targets): modifies the attacking player's damage, so you can for example add +5 fire damage or turn 30% of the damage to fire
- [_DDD Attacked_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator) with target [_Other_](https://github.com/fonnymunkey/Socketed/wiki/Targets): modifies the attacking mob's damage, so you could for example reduce their fire damage by -5 or multiply it by 0.5. Recommended is using [_DDD Resistance_](https://github.com/fonnymunkey/Socketed/wiki/DDD-Resistance-Effect) for that instead. This can't be directly activated, since the damage is determined before the hit armor pieces are known

## Operations

| Operation | Amount | Example Tooltip | What it does |
|---|---|---|---|
| ADD | flat damage | +5 Fire Damage | Adds the amount to the damage of the type |
| MULTIPLY_EXTRA | 0.5 = 50% | +50% Total Damage as Fire | Adds the amount times the total damage as damage of the type |
| CONVERT | 0.3 = 30% | Turn 30% Damage to Fire | Turns the amount of the damage of every other type into the type, the total damage stays the same |
| MULTIPLY_TYPE | factor, 1.5 = x1.5 | x1.5 Fire Damage | Multiplies the damage of the type, does nothing if the hit doesn't deal damage of that type |

All DDD Damage effects activated in one hit (from the attacker and the defender) get applied together in a fixed order, so the order of gems doesn't matter:

1. CONVERT: all converts read the damage from before any conversion. Converts to the same type add up. A type never converts to itself, so "Turn 30% Damage to Fire" leaves existing fire damage alone and takes 30% of every other type. If the converts a type gives up add up to more than 100% (for example 80% to Fire and 60% to Cold), they get scaled down proportionally (57% Fire, 43% Cold), so no damage gets created or lost
2. ADD and MULTIPLY_EXTRA: MULTIPLY_EXTRA uses the total damage after conversion and before any ADD or MULTIPLY_EXTRA, so multiple MULTIPLY_EXTRA effects don't feed into each other
3. MULTIPLY_TYPE: multipliers of the same type add up, two x1.5 make x2

Damage of a type can't go below 0. CONVERT and MULTIPLY_TYPE don't allow negative amounts.

Example, turning 30% of the damage to fire with a 50% chance:

```
"Effect Type": "DDD Damage",
"Damage Type": "ddd_fire",
"Amount": 0.3,
"Operation": "CONVERT",
"Activator": {
	"Activator Type": "DDD Attacking",
	"Directly Activated": true,
	"Condition": {"Condition Type": "Chance", "Chance": 0.5}
},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "MAINHAND"
```
