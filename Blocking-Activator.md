### Activator Type: _Blocking_

- _Directly Activated_, default false

This activator will activate its effects when the gem wielding player blocks a melee or ranged attack with a shield. The "other" entity is the attacker whose attack was blocked (the shooter for ranged attacks).

If directly activated is enabled, this activator will only trigger if the gem is socketed on the shield used to block, otherwise the activator will trigger in any slot.

This activator uses a CancelEventCallback, so [_Cancel Event_](https://github.com/fonnymunkey/Socketed/wiki/Cancel-Event-Effect) can be used to make the block fail, letting the attack hit the player anyway.

Example, knocking back the attacker when blocking with this shield:

```
"Effect Type": "Knockback",
"Strength": 1.5,
"Activator": {"Activator Type": "Blocking", "Directly Activated": true},
"Targets": [{"Target Type": "Other"}],
"Equipment Slot Type": "OFFHAND"
```
