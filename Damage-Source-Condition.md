### Condition Type: _Damage Source_

- _Allows Melee_, default true
- _Allows Ranged_, default true
- _Allows Other_, default true

This condition checks a damage source which is provided by the activator. Works by default with any event having a getSource() method, so for example LivingAttack, LivingHurt, LivingDamage, DDD DetermineDamage and DDD GatherDefenses. It requires the activator to provide the event though (using the GenericEventCallback), which by default only works with Attack and Attacked Activators. It can by default allow melee, ranged or other damage sources. Other damage sources are automatically disabled by Attack and Attacking Activators, so disabling this option won't do anything with the default attack activators.