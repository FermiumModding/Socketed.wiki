### Effect Type: _Lightning_

- _Damage_, default 5, any float of at least 0
- _Sets Fire_, default false
- _Natural Strike_, default false

Using this activatable effect will strike the target with a visual lightning bolt on activation and deal the given damage as lightning damage, caused by the gem wielding player. The lightning bolt itself doesn't set blocks on fire or damage other entities.

Sets Fire sets the target on fire for 8 seconds, like vanilla lightning.

Natural Strike also applies the vanilla effects of being struck by lightning, for example turning pigs into zombie pigmen, villagers into witches or creepers into charged creepers. This also deals the vanilla lightning damage and sets the target on fire, on top of the defined damage.

Lightning effects can't activate other lightning effects, so they won't chain endlessly.

Example sometimes smiting attacked mobs:

```
"Effect Type": "Lightning",
"Damage": 8,
"Activator": {
	"Activator Type": "Attacking",
	"Condition": {"Condition Type": "Chance", "Chance": 0.1}
},
"Targets": [{"Target Type": "Other"}],
"Equipment Slot Type": "MAINHAND"
```
