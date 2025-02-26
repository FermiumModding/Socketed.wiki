Activatable Gems define a list of targets on which the activated effect will apply on.

Default Socketed target types are
- Self
- Other
- Self AOE
- Other AOE

Example: A potion gem effect will 
- Self: apply the potion effect on the player that wears the gems in their sockets
- Other: apply the potion effect on the "other" entity defined by the activator (for example the hit entity in Attacking activator)
- Self AOE: apply the potion effect on entities around the player, excluding the player itself
- Other AOE: apply the potion effect on the "other" entity defined by the activator, excluding that "other" entity.

AOE targets require a specified "Block Range" integer, which will be used to find entities in an AABB around the target with the specified radius. 