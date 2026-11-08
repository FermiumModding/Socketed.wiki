## Condition Types

### Socketed
- [Chance](https://github.com/fonnymunkey/Socketed/wiki/Chance-Condition)
- [Inverted](https://github.com/fonnymunkey/Socketed/wiki/Inverted-Condition)
- [Multi](https://github.com/fonnymunkey/Socketed/wiki/Multi-Condition)

### [Socketed Standard Expansion](https://github.com/fonnymunkey/SocketedStandardExpansion)
- [Attack Cooldown](https://github.com/fonnymunkey/Socketed/wiki/Attack-Cooldown-Condition)
- [Biome](https://github.com/fonnymunkey/Socketed/wiki/Biome-Condition)
- [Biome Type](https://github.com/fonnymunkey/Socketed/wiki/Biome-Type-Condition)
- [Block](https://github.com/fonnymunkey/Socketed/wiki/Block-Condition)
- [Creature Attribute](https://github.com/fonnymunkey/Socketed/wiki/Creature-Attribute-Condition)
- [Damage Source](https://github.com/fonnymunkey/Socketed/wiki/Damage-Source-Condition)
- [Dimension](https://github.com/fonnymunkey/Socketed/wiki/Dimension-Condition)
- [Distance](https://github.com/fonnymunkey/Socketed/wiki/Distance-Condition)
- [Elevation](https://github.com/fonnymunkey/Socketed/wiki/Elevation-Condition)
- [Entity](https://github.com/fonnymunkey/Socketed/wiki/Is-Specific-Entity-Condition)
- [Entity State](https://github.com/fonnymunkey/Socketed/wiki/Entity-State-Condition)
- [Health Percent](https://github.com/fonnymunkey/Socketed/wiki/Health-Percent-Condition)
- [Is Boss](https://github.com/fonnymunkey/Socketed/wiki/Is-Boss-Condition)
- [Light Level](https://github.com/fonnymunkey/Socketed/wiki/Light-Level-Condition)
- [Moon Phase](https://github.com/fonnymunkey/Socketed/wiki/Moon-Phase-Condition)
- [Potion Active](https://github.com/fonnymunkey/Socketed/wiki/Potion-Active-Condition)
- [Time Of Day](https://github.com/fonnymunkey/Socketed/wiki/Time-Of-Day-Condition)
- [Weather](https://github.com/fonnymunkey/Socketed/wiki/Weather-Condition)

## Who to check for

Many conditions check for entity properties like whether the entity is burning etc. In situations like attacks it does matter what entity is checked.
For these, conditions can define an optional value 

```
"Check For Player": true 
```

which is disabled by default. When enabled, the gem wielding player will be checked for this condition, otherwise it is always the "other" entity involved in the activation (so for example the attacking entity or targeted entity)