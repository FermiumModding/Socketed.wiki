### Activator Type: _Jump_

- no sub options

This activator will activate its effects when the gem wielding player jumps. It is a single entity activator, so both player and other will be the player entity.

Example, jumping higher:

```
"Effect Type": "Launch",
"Strength": 0.3,
"Activator": {"Activator Type": "Jump"},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "FEET"
```
