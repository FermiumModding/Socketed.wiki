All activatable effects require an activator to activate the effect in specified scenarios. Activators can define a [_Condition_](https://github.com/fonnymunkey/Socketed/wiki/Conditions) they will check when they try to activate the effect.

## Activator Types

- [Passive](https://github.com/fonnymunkey/Socketed/wiki/Passive-Activator)
- [Attacking](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator)
- [Attacked](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator)
- [Death Totem Check](https://github.com/fonnymunkey/Socketed/wiki/Death-Totem-Check-Activator)
- [Multi Effect](https://github.com/fonnymunkey/Socketed/wiki/Multi-Effect-Activator)

[RLSocketed](https://github.com/Nischhelm/RLSocketed/) adds
- Dodge

[DistinctSocketedDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions) adds
- DDD Attacking
- DDD Attacked

Example:

```
"Activator": {
	"Activator Type": "Passive",
	"Activation Rate": 20,
	"Condition": {"Condition Type": "Is Burning"}
}
````