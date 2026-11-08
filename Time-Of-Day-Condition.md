### Condition Type: _Time Of Day_

- _Time_, any of DAY, SUNSET, NIGHT, SUNRISE, overrides Start Time and End Time
- _Start Time_, required if no Time is defined, any integer between 0 and 24000
- _End Time_, required if no Time is defined, any integer between 0 and 24000

This condition checks the time of day (specifically in the world of the "other" entity), either by a preset or a custom time range in ticks. It always fails in dimensions that are not surface worlds, like the nether or the end.

Presets:

- DAY, 0 to 12000
- SUNSET, 12000 to 13000
- NIGHT, 13000 to 23000
- SUNRISE, 23000 to 24000

Start and end time can not be the same. If the start time is bigger than the end time, the range wraps around midnight, so start 22000 and end 2000 checks from tick 22000 to tick 2000 of the next day.

Example:

```
"Condition": {
	"Condition Type": "Time Of Day",
	"Start Time": 18000,
	"End Time": 20000
}
```
