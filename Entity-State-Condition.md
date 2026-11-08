### Condition Type: _Entity State_

- _State_, required, any of the states below
- _Check For Player_, default false

This condition checks if the "other" entity (or the player if check for player enabled) is in the given state.

States:

- BURNING, is on fire
- WET, is in water or rain
- IN_WATER, is in water
- IN_LAVA, is in lava
- MOUNTED, is riding another entity
- SNEAKING
- SPRINTING
- ON_GROUND, is standing on a block
- AIRBORNE, is not on the ground, not in water or lava, not on a ladder and not riding
- ON_LADDER, is on a ladder or vine
- ELYTRA_FLYING
- USING_ITEM, is using an item, like drawing a bow, eating or blocking
- BLOCKING, is blocking with a shield

Example:

```
"Condition": {
	"Condition Type": "Entity State",
	"State": "SNEAKING",
	"Check For Player": true
}
```
