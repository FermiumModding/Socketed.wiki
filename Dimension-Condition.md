### Condition Type: _Dimension_

- _Dimension Id_, integer, required if no Dimension Name is defined
- _Dimension Name_, required if no Dimension Id is defined

This condition checks if the "other" entity is in a specific dimension, either by its numeric id (0 = overworld, -1 = nether, 1 = end) or its dimension type name (for example "overworld", "the_nether", "the_end"). If both are defined, the id is used.

Example:

```
"Condition": {
	"Condition Type": "Dimension",
	"Dimension Id": -1
}
```
