# item_block_tag

Will deal damage to the tool when used. Only on `minecraft:armor_stand`. More tags are planned to be added in the next version

## Parameters
```
BlockTag - The root tag.
 ├ id: (string) The id of the custom block.
 ├ material: (string) The vanilla minecraft block to use. Keep note of all the vanilla behvaiors.
 ├ loot: 
 | ├ ignore_gamemode: (boolean) when true the loot will drop no matter what gaemmode the player is. default: false.
 | ├ type: (enum) types: `loot` will use the table. `this` will drop the custom block.
 | └ table: (string) needed if type=loot. referances a loot_table.
 └ on_destory: (obj) when the block has been broken. Event Trigger
```
[Back to top](#)
## Example
```jsonc
{
    "BlockTag": {
        "id": "custom:block",
        "material": "minecraft:cobblestone",
        "loot": {
            "ignore_gaemmode": true,
            "type": "minecraft:loot",
            "table": "<the loot-table to use>"
        },
        "on_destory": {}
    }
}
```
[Back to top](#)