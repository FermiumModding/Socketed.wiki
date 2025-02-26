Filters define what items or types of items will be a specific gem. 
So for example all stone variants can be the same gem, while it is also possible to define per item metadata what specific gem it will be (for gem qualities for example)

## Filter Types
### Item

- _Item Name_, required, modid:itemname
- _Item Metadata_, default 0
- _Strict Metadata_, default false

### Ore Dictionary

- _Ore Dictionary Name_, required, OreDictionary entry like oreGold
- _Strict Metadata_, default true

Setting _Strict Metadata_ to true will only use items with the specified metadata for this gem. With oreDictionary entries this is important, as Lapis only differs from other dyes by its metadata.