### Activator Type: _Attacking_

- _Directly Activated_, default false
- _Event Type_, any of ATTACK, HURT or DAMAGE, default HURT

This activator will activate its effects when the gem wielding player attacks a target.

If directly activated is enabled, this activator will only get trigger if the gem with the effect using this activator is socketed on the attacking weapon, otherwise the activator will always trigger.

The property Event Type allows to modify in which phase of the attack the effect gets activated. ATTACK is before shield, iframe and other blocking checks, HURT after iframe checks, DAMAGE after armor/protection/resistance checks, right before the possible death.