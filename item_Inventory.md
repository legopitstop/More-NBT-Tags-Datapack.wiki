Inventory to store items and save them.
## Parameters
```
Inventory - The root tag.
 ├ can_be_siphoned_from: (bool) Can hoppers suck items out of this inventory.
 ├ inventory_size: (int) 	(Not Functional) How many slots the inventory will have. default: 26
 ├ inventory_name: (RAW JSON) The text to display inside the container/inventory. Excepts Raw JSON.
 ├ inventory_layout: (enum array) (Not Functional) How to layout the slots. Valid Strings: "inline","center=top","center=bottom","center=middle"
 ├ inventory_type: (enum) The preset inventory to use. Valid Strings: "chest","hopper"
 ├ display_block: Display a diffrent block inside the minecart.
 | ├ Name: (string) The name and id of the block
 | └ BlockStates: (obj) If the block has optional blockstates you can place them here.
 ├ auto_save: Where to save the containers items to.
 | ├ storage: (enum) storage="item" it will save the containers items onto the selecteditem.
 | ├ save_fillers: (bool) (Not Functional) When false it will attemt to not save the UI items.
 | └ visable: (bool) Show the items via lore when the container isnt open, like shulker boxes.
 └ filter: (Not Functional) white/blacklisted items that are allowed in the slots.
   ├ whitelist: (string array) Items that are allowed.
   └ blacklist: (string array) Items that are not allowed.
```
[Back to top](#Inventory%20Tags)
## Example
```jsonc
{
    "Inventory": {
        "can_be_siphoned_from": false,
        "inventory_name": "{\"text\":\"Custom Inventory Name\"}",
        "inventory_type": "chest",
        "display_block": {
            "Name": "minecraft:barrel",
            "BlockStates": {
                "facing": "top"
            }
        },
        "auto_save": {
            "storage": "item"
        }
    }
}
```
[Back to top](#Inventory%20Tags)