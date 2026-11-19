Activatable Gems define a list of targets on which the activated effect will apply on.

Default Socketed target types are
- _Self_
- _Other_
- _Self AOE_
- _Other AOE_

A potion gem effect will 
- _Self_: apply the potion effect on the player that wears the gems in their sockets
- _Other_: apply the potion effect on the "other" entity defined by the activator (for example the hit entity in Attacking activator)
- _Self AOE_: apply the potion effect on entities around the player, excluding the player itself
- _Other AOE_: apply the potion effect on the "other" entity defined by the activator, excluding that "other" entity.

AOE targets require a specified _Block Range_ integer, which will be used to find entities in an AABB around the target with the specified radius. They also accept an optional _Max Targets_ integer, which will make the effect only affect a specified amount of targets.

## Conditions

Every target can have a [condition](https://github.com/fonnymunkey/Socketed/wiki/Conditions). Different than the condition of the [Activator](https://github.com/fonnymunkey/Socketed/wiki/Activators#conditions), this condition will be checked for each entity that will be a target of this effect. So for example in _Self AOE_ the activator condition checks on activation, while the target condition will check for each AOE target around the player. This allows for example to set a chance for the effect to trigger individually by affected entity instead of globally for all targets. The _Max Targets_ count of AOE Targets will only count those targets that fulfil the given condition(s).

Example where an effect will trigger on bystanding enemies if they are burning, and can apply on the player with a rare chance of 1%:

```
"Targets": [
        {
          "Target Type": "Self AOE",
          "Condition": { "Condition Type": "Entity State", "State": "BURNING" }
        },
        { 
          "Target Type": "Self",
          "Condition": { "Condition Type": "Chance", "Chance":0.01 }
        }
]
```