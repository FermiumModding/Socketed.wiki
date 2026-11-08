### Effect Type: _Disable Shield_

- _Duration_, default 100, any integer above 0, in ticks

Using this activatable effect will disable the target's shield if it is currently blocking, the same way axes do. For players, the shield goes on cooldown for the given duration. Other entities just stop blocking.

Example:

```
"Effect Type": "Disable Shield",
"Duration": 60,
"Activator": {"Activator Type": "Attacking", "Event Type": "ATTACK"},
"Targets": [{"Target Type": "Other"}],
"Equipment Slot Type": "MAINHAND"
```

Note: use the ATTACK event type to disable the shield before the attack gets blocked, as HURT and DAMAGE only happen after the shield check.
