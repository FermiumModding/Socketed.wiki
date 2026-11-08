### Effect Type: _Launch_

- _Strength_, required, any float above 0

Using this activatable effect will launch the target upwards on activation. If the target is currently falling, the fall is stopped first, so the launch strength is always the same.

Example launching attacked mobs:

```
"Effect Type": "Launch",
"Strength": 0.8,
"Activator": {"Activator Type": "Attacking", "Directly Activated": true},
"Targets": [{"Target Type": "Other"}],
"Equipment Slot Type": "MAINHAND"
```
