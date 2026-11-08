### Activator Type: _Environmental Damage_

- _Event Type_, any of ATTACK, HURT or DAMAGE, default HURT

This activator will activate its effects when the gem wielding player takes damage that is not caused by another entity, for example fall damage, fire, lava, drowning, suffocation, starvation or cactus. There is no "other" entity involved.

The property Event Type allows to modify in which phase of the damage the effect gets activated, the same way as in the [_Attacked_](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator) activator. ATTACK is before iframe and other blocking checks, HURT after iframe checks, DAMAGE after armor/protection/resistance checks, right before the possible death. ATTACK can be used to fully prevent the damage with [_Cancel Event_](https://github.com/fonnymunkey/Socketed/wiki/Cancel-Event-Effect), but it also fires while the player is already invulnerable due to iframes.

This activator provides the damage event to its effects, so the [_Damage Source_](https://github.com/fonnymunkey/Socketed/wiki/Damage-Source-Condition) condition can be used to only activate for specific damage types, and [_Damage Modifier_](https://github.com/fonnymunkey/Socketed/wiki/Damage-Modifier-Effect) can change the damage taken.

Example, halving lava damage:

```
"Effect Type": "Damage Modifier",
"Amount": 0.5,
"Operation": "MULTIPLY",
"Activator": {
	"Activator Type": "Environmental Damage",
	"Condition": {"Condition Type": "Damage Source", "Required Damage Type": "lava"}
},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "BODY"
```
