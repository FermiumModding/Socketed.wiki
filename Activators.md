All [activatable effects](https://github.com/fonnymunkey/Socketed/wiki/Activatable-Effect) require an activator to activate the effect in specified scenarios. Activators can define a [_Condition_](https://github.com/fonnymunkey/Socketed/wiki/Conditions) they will check when they try to activate the effect.

## Activator Types

### Socketed
- [Attacked](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator)
- [Attacking](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator)
- [Kill](https://github.com/fonnymunkey/Socketed/wiki/Kill-Activator)
- [Multi Effect](https://github.com/fonnymunkey/Socketed/wiki/Multi-Effect-Activator)
- [Passive](https://github.com/fonnymunkey/Socketed/wiki/Passive-Activator)

### [Socketed Standard Expansion](https://github.com/fonnymunkey/SocketedStandardExpansion)
- [Block Break](https://github.com/fonnymunkey/Socketed/wiki/Block-Break-Activator)
- [Blocking](https://github.com/fonnymunkey/Socketed/wiki/Blocking-Activator)
- [Death Totem Check](https://github.com/fonnymunkey/Socketed/wiki/Death-Totem-Check-Activator)
- [Environmental Damage](https://github.com/fonnymunkey/Socketed/wiki/Environmental-Damage-Activator)
- [Fall](https://github.com/fonnymunkey/Socketed/wiki/Fall-Activator)
- [Jump](https://github.com/fonnymunkey/Socketed/wiki/Jump-Activator)
- [Ranged Shot](https://github.com/fonnymunkey/Socketed/wiki/Ranged-Shot-Activator)
- [Targeted](https://github.com/fonnymunkey/Socketed/wiki/Targeted-Activator)

### [RLSocketed](https://github.com/Nischhelm/RLSocketed/)
- [Dodge](https://github.com/fonnymunkey/Socketed/wiki/Dodge-Activator), requires Elenai Dodge

### [DistinctSocketDescriptions](https://github.com/Nischhelm/DistinctSocketDescriptions), requires Distinct Damage Descriptions
- [DDD Attacked](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacked-Activator)
- [DDD Attacking](https://github.com/fonnymunkey/Socketed/wiki/DDD-Attacking-Activator)

## Conditions

Conditions will be checked for the "other" entity involved in the activation, which can be the player itself if there is no other entity (for example passive activation). Conditions can define to always check the player instead using the _Check For Player_ property. This condition will check per activation, while the condition defined in [targets](https://github.com/fonnymunkey/Socketed/wiki/Targets#conditions) will check per and for each effect target.

Example:

```
"Activator": {
	"Activator Type": "Passive",
	"Activation Rate": 20,
	"Condition": {"Condition Type": "Entity State", "State": "BURNING", "Check For Player": true}
}
```