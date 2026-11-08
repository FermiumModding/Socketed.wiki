### Effect Type: _Heal_

- _Amount_, default 0, any float of at least 0
- _Damage Percent_, default 0, any float between 0 and 1

Using this activatable effect will heal the target on activation. At least one of the two values has to be above 0.

Amount heals a flat amount of health. Damage Percent heals a percentage of the damage of the activating hit (with 1 = 100%), which requires an activator with the HURT or DAMAGE event type, like [_Attacking_](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator), [_Attacked_](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator) or [_Environmental Damage_](https://github.com/fonnymunkey/Socketed/wiki/Environmental-Damage-Activator). Both can be combined.

Example, healing for 10% of the dealt damage (lifesteal):

```
"Effect Type": "Heal",
"Damage Percent": 0.1,
"Activator": {"Activator Type": "Attacking", "Event Type": "DAMAGE"},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "MAINHAND"
```
