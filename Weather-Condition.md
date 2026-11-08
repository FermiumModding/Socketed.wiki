### Condition Type: _Weather_

- _Weather_, required, any of CLEAR, RAIN, THUNDER
- _Require Exposed_, default false
- _Check For Player_, default false

This condition checks the weather (specifically in the world of the "other" entity, or the player if _Check For Player_ enabled). RAIN succeeds during both rain and thunderstorms, THUNDER only during thunderstorms.

If require exposed is enabled, the entity also needs to be outside: for CLEAR it needs to be able to see the sky, for RAIN and THUNDER rain needs to be falling at its position (so it doesn't count in deserts or snowy biomes).

Example:

```
"Condition": {
	"Condition Type": "Weather",
	"Weather": "THUNDER",
	"Require Exposed": true,
	"Check For Player": true
}
```
