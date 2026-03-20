## Condition Types

- [Biome](https://github.com/fonnymunkey/Socketed/wiki/Biome-Condition)
- [Biome Type](https://github.com/fonnymunkey/Socketed/wiki/Biome-Type-Condition)
- [Chance](https://github.com/fonnymunkey/Socketed/wiki/Chance-Condition)
- [Damage Source](https://github.com/fonnymunkey/Socketed/wiki/Damage-Source-Condition)
- [Distance](https://github.com/fonnymunkey/Socketed/wiki/Distance-Condition)
- [Elevation](https://github.com/fonnymunkey/Socketed/wiki/Elevation-Condition)
- [Health Percent](https://github.com/fonnymunkey/Socketed/wiki/Health-Percent-Condition)
- [Inverted](https://github.com/fonnymunkey/Socketed/wiki/Inverted-Condition)
- [Is Boss](https://github.com/fonnymunkey/Socketed/wiki/Is-Boss-Condition)
- [Is Burning](https://github.com/fonnymunkey/Socketed/wiki/Is-Burning-Condition)
- [Is Specific Entity](https://github.com/fonnymunkey/Socketed/wiki/Is-Specific-Entity-Condition)
- [Is Wet](https://github.com/fonnymunkey/Socketed/wiki/Is-Wet-Condition)
- [Light Level](https://github.com/fonnymunkey/Socketed/wiki/Light-Level-Condition)
- [Multi](https://github.com/fonnymunkey/Socketed/wiki/Multi-Condition)
- [Potion Active](https://github.com/fonnymunkey/Socketed/wiki/Potion-Active-Condition)
- [Attack Cooldown](https://github.com/FermiumModding/Socketed/wiki/Attack-Cooldown-Condition)

## Who to check for

Many conditions check for entity properties like whether the entity is burning etc. In situations like attacks it does matter what entity is checked.
For these, conditions can define an optional value 

```
"Check For Player": true 
```

which is disabled by default. When enabled, the gem wielding player will be checked for this condition, otherwise it is always the "other" entity involved in the activation (so for example the attacking entity or targeted entity)