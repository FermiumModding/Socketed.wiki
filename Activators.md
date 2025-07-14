All [activatable effects](https://github.com/fonnymunkey/Socketed/wiki/Activatable-Effect) require an activator to activate the effect in specified scenarios. Activators can define a [_Condition_](https://github.com/fonnymunkey/Socketed/wiki/Conditions) they will check when they try to activate the effect.

## Activator Types

- [Attacking](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator)
- [Attacked](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator)
- [Death Totem Check](https://github.com/fonnymunkey/Socketed/wiki/Death-Totem-Check-Activator)
- [Multi Effect](https://github.com/fonnymunkey/Socketed/wiki/Multi-Effect-Activator)
- [Passive](https://github.com/fonnymunkey/Socketed/wiki/Passive-Activator)
- [Targeted](https://github.com/fonnymunkey/Socketed/wiki/Targeted-Activator)

[RLSocketed](https://github.com/Nischhelm/RLSocketed/) adds
- Dodge

[DistinctSocketedDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions) adds
- DDD Attacking
- DDD Attacked

## Conditions

Conditions will be checked for the "other" entity involved in the activation, which can be the player itself if there is no other entity (for example passive activation). Conditions can define to always check the player instead using the _Check For Player_ property. This condition will check per activation, while the condition defined in [targets](https://github.com/fonnymunkey/Socketed/wiki/Targets#conditions) will check per and for each effect target.

Example:

```
"Activator": {
	"Activator Type": "Passive",
	"Activation Rate": 20,
	"Condition": {"Condition Type": "Is Burning"}
}
````