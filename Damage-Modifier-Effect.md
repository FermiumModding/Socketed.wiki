### Effect Type: _Damage Modifier_

- _Amount_, required, any float
- _Operation_, default ADD, ADD or MULTIPLY

Using this activatable effect will change the damage of the activating hit, either by adding the amount (negative amounts reduce the damage) or multiplying it by the amount. Damage can't go below 0, and multiply amounts can't be negative.

Only changes the damage if the target of the effect is the entity being hit. So with the [_Attacking_](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator) activator, use the _Other_ target to change the damage dealt. With the [_Attacked_](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator) or [_Environmental Damage_](https://github.com/fonnymunkey/Socketed/wiki/Environmental-Damage-Activator) activator, use the _Self_ target to change the damage taken.

Requires the HURT or DAMAGE event type. The ATTACK event type has no damage that can be changed yet. HURT changes the damage before armor and resistances, DAMAGE after them.

Example, taking 20% less damage from bosses:

```
"Effect Type": "Damage Modifier",
"Amount": 0.8,
"Operation": "MULTIPLY",
"Activator": {
	"Activator Type": "Attacked",
	"Condition": {"Condition Type": "Is Boss"}
},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "BODY"
```
