### Effect Type: _Damage_

- _Amount_, required, any float above 0
- _Damage Type_, default "player", the name of the damage source
- _Bypass Armor_, default false
- _Bypass IFrames_, default false

Using this activatable effect will deal the given amount of extra damage to the target on activation, caused by the gem wielding player.

The damage type is the name of the damage source, which other mods and the [_Damage Source_](https://github.com/fonnymunkey/Socketed/wiki/Damage-Source-Condition) condition can check. Using "thorns" will mark the damage as thorns damage. Bypass armor makes the damage ignore armor.

Bypass IFrames allows the damage to hit targets that are still invulnerable from being hit, for example the target of the attack that activated this effect. Without it, the extra damage is often blocked by the iframes of that hit. The target's iframes are restored afterwards.

Damage effects can't activate other damage effects, so they won't chain endlessly.

Example, dealing 4 extra damage to entities around the hit target:

```
"Effect Type": "Damage",
"Amount": 4,
"Activator": {"Activator Type": "Attacking", "Directly Activated": true},
"Targets": [{"Target Type": "Other AOE", "Block Range": 3}],
"Equipment Slot Type": "MAINHAND"
```
