Gems have the following properties:

- _Display Name_, required, lang key recommended
- _Gem Tier_, default 0
- _Text Color_, [minecraft textformatting names](https://minecraft.fandom.com/wiki/Formatting_codes), default GRAY
- _Effects_, List of [Gem Effects](https://github.com/fonnymunkey/Socketed/wiki/Effect-Types)
- _Filters_, List of [Filters](https://github.com/fonnymunkey/Socketed/wiki/Filters) to define what item(s) will be this type of gem


Example:
```
{
  "Display Name": "socketed.tooltip.default.wikigem",
  "Gem Tier": 0,
  "Text Color": "WHITE",
  "Effects": [
    {
      "Effect Type": "Attribute",
      "Equipment Slot Type": "ALL",
      "Attribute Name": "generic.luck",
      "Modifier Amount": "[1 : 2] int",
      "Modifier Operation": 0
    }
  ],
  "Filters": [
    {
      "Filter Type": "Item",
      "Item Name": "minecraft:egg",
      "Item Metadata": 0,
      "Strict Metadata": false
    }
  ]
}
```