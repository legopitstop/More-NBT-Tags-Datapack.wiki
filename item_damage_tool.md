Will deal damage to the tool when used. Only on `minecraft:carrot_on_a_stick` and `minecraft:warped_fungus_on_a_stick`
## Parameters
```
damage_tool - The root tag.
 ├ remove: (int) How much damage to remove from the tool
 ├ break_sound: (bool) Use the break sound when the item has been consumed/broken. (may add more customizeability to this.)
 └ disappears: (bool) Make the item disapper/turn into air when broken. (may add more customizeability to this.)
```
[Back to top](#Damage%20Tool%20Tags)
## Example
```jsonc
{
    "damage_tool": {
        "damage": 2,
        "break_sound": true,
        "disappears": true
    }
}
```
[Back to top](#Damage%20Tool%20Tags)