Tags that are only for food items.

## Parameters
```
food - The root tag.
 ├ on_consume: (obj) Event Trigger
 └ using_converts_to: (obj) Will give the item when it is consumed.
   ├ id: (string) The item's ID.
   └ tag: (string) The item's optional NBT.
```
[Back to top](#)
## Example
```jsonc
{
    "food": {
        "on_consume": {},
        "using_converts_to": {
            "id": "minecraft:glass_bottle",
            "tag": "{display:{Name:'{\"text\":\"Custom NBT Item\",\"italic\":false}',Lore:[{\"text\":\"This item has custom NBT data.\",\"color\":\"gray\",\"italic\":false}]}}"
        }
    }
}
```
[Back to top](#)