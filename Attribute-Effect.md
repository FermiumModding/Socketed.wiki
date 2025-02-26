- Attribute Name, required, generic.attackDamage
- Modifier Amount, required, [Random Value Range](https://github.com/fonnymunkey/Socketed/wiki/Random-Value-Range)
- Modifier Operation, required, 0=ADD, 1=MULT_BASE, 2=MULT_TOTAL

For a more detailed explanation of the operations, see [Minecraft Wiki](https://minecraft.wiki/w/Attribute#Operations)

Example:

```
"Effects": [
    {
      "Attribute Name": "generic.attackDamage",
      "Modifier Amount": "[2 : 3] int",
      "Modifier Operation": 0,
      "Effect Type": "Attribute",
      "Equipment Slot Type": "HAND"
    }
]
```