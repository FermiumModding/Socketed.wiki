### Activator Type: _Kill_

- no sub options

This activator will activate its effects when the gem wielding player kills an entity, either in melee or with a ranged attack (via LivingDeathEvent). The "other" entity is the killed entity.

It does not activate if another mod already prevented the death.

This activator provides the death event to its effects, so [_Cancel Event_](https://github.com/fonnymunkey/Socketed/wiki/Cancel-Event-Effect) can be used to prevent the kill. If the death is cancelled, the killed entity's health will be set to 1. Conditions like [_Damage Source_](https://github.com/fonnymunkey/Socketed/wiki/Damage-Source-Condition) can check the damage source of the killing blow. Can be used with [_Bonus Drops_](https://github.com/fonnymunkey/Socketed/wiki/Bonus-Drops-Effect) to roll the killed entity's loot table again.

Example activating on ranged kills:

```
"Activator": {
	"Activator Type": "Kill",
	"Condition": {"Condition Type": "Damage Source", "Require Ranged": true}
}
```
