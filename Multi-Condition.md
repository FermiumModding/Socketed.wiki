### Condition Type: _Multi_

- _Logic Type_, required, AND or OR
- _Sub-Conditions_, required, list of at least 2 conditions

This condition combines multiple sub conditions with an AND or an OR operation, so either all of the sub conditions have to be met (AND), or at least one of them (OR).

Example:

```
"Condition": {
	"Condition Type": "Multi",
	"Logic Type": "AND",
	"Sub-Conditions": [
		{"Condition Type": "Chance", "Chance": 0.5},
		{"Condition Type": "Entity State", "State": "BURNING"}
	]
}
```