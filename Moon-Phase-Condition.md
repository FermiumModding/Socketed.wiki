### Condition Type: _Moon Phase_

- _Moon Phase_, required, any of FULL_MOON, WANING_GIBBOUS, THIRD_QUARTER, WANING_CRESCENT, NEW_MOON, WAXING_CRESCENT, FIRST_QUARTER, WAXING_GIBBOUS

This condition checks the current moon phase in the world of the "other" entity. It always fails in dimensions that are not surface worlds, like the nether or the end.

Note that the moon phase changes every day, not only at night. Combine it with a [_Time Of Day_](https://github.com/fonnymunkey/Socketed/wiki/Time-Of-Day-Condition) condition in a [_Multi_](https://github.com/fonnymunkey/Socketed/wiki/Multi-Condition) condition if it should only apply at night.

Example:

```
"Condition": {
	"Condition Type": "Multi",
	"Logic Type": "AND",
	"Sub-Conditions": [
		{"Condition Type": "Moon Phase", "Moon Phase": "FULL_MOON"},
		{"Condition Type": "Time Of Day", "Time": "NIGHT"}
	]
}
```
