### Condition Type: _Damage Source_

- _Require Melee_, default false
- _Require Ranged_, default false
- _Required Damage Type_, default empty ("")

This condition checks a damage source which is provided by the activator. Works by default with any event having a getSource() method, so for example LivingAttack, LivingHurt, LivingDamage, DDD DetermineDamage and DDD GatherDefenses. It requires the activator to provide the event though, which works with the [_Attacking_](https://github.com/fonnymunkey/Socketed/wiki/Attacking-Activator), [_Attacked_](https://github.com/fonnymunkey/Socketed/wiki/Attacked-Activator), [_Kill_](https://github.com/fonnymunkey/Socketed/wiki/Kill-Activator), [_Blocking_](https://github.com/fonnymunkey/Socketed/wiki/Blocking-Activator) and [_Environmental Damage_](https://github.com/fonnymunkey/Socketed/wiki/Environmental-Damage-Activator) activators. It can by default require the damage source to be melee or ranged or specific named damage sources (onFire, magic, etc).

Example, only activating on fire damage:

```
"Condition": {
	"Condition Type": "Damage Source",
	"Required Damage Type": "onFire"
}
```
