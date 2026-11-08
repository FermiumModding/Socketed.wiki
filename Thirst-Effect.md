### Effect Type: _Thirst_

Added by [RLSocketed](https://github.com/Nischhelm/RLSocketed/), requires [SimpleDifficulty](https://www.curseforge.com/minecraft/mc-mods/simpledifficulty)

- _Amount_, required, any integer

Using this activatable effect will add the given amount to the player's thirst level on activation (negative amounts make the player thirstier). It always affects the gem wielding player, regardless of the target.

Example refilling thirst every minute:

```
"Effect Type": "Thirst",
"Amount": 1,
"Activator": {"Activator Type": "Passive", "Activation Rate": 1200},
"Targets": [{"Target Type": "Self"}],
"Equipment Slot Type": "HEAD"
```
