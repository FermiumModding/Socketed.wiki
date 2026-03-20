### Effect Type: _Attribute_

- _Attribute Name_, required, generic.attackDamage
- _Modifier Amount_, required, [Random Value Range](https://github.com/fonnymunkey/Socketed/wiki/Random-Value-Range)
- _Modifier Operation_, required, 0=ADD, 1=MULT_BASE, 2=MULT_TOTAL
- _Stackable_, optional, boolean(true/false)

For a more detailed explanation of the operations, see [Minecraft Wiki](https://minecraft.wiki/w/Attribute#Operations)

Unstackable attribute effects will only apply once per identical (same attribute, same amount range, same operation, same slot type) attribute effect.

Example:

```
"Effects": [
    {
      "Effect Type": "Attribute",
      "Attribute Name": "generic.attackDamage",
      "Modifier Amount": "[2 : 3] int",
      "Modifier Operation": 0,
      "Equipment Slot Type": "HAND"
    }
]
```

Note: Some attribute effects will only apply during attacks.

- Reach Distance, Attack Damage and Attack Speed on weapons will only apply when attacking
- Armor and Armor Toughness on armor will only apply when getting attacked