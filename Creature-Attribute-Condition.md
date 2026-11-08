### Condition Type: _Creature Attribute_

- _Creature Attribute_, required, any of UNDEFINED, UNDEAD, ARTHROPOD, ILLAGER or modded ones
- _Check For Player_, default false

This condition checks the creature attribute of the "other" entity (or the player if check for player enabled). UNDEAD for example covers zombies, skeletons and withers, ARTHROPOD covers spiders, silverfish and endermites. These are the same creature attributes that Smite and Bane of Arthropods use. Mods can add creature attributes.

Example:

```
"Condition": {
	"Condition Type": "Creature Attribute",
	"Creature Attribute": "UNDEAD"
}
```
