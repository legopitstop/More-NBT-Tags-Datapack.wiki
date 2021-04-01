(Not added) Similar to 'throwable' but acts more like a bow.
## Parameters
```
shooter - The root tag.
 ├ max_draw_duration (int) Draw Duration.
 ├ max_launch_power: (int) Launch power.
 └ ammunition: Throwable item component. Throwable items, such as a arrow.
   ├ entity: (string) The item/entity to throw.
   └ nbt: (string) opt nbt that the entity has.
```
[Back to top](#Shooter%20Tags)
## Example
```jsonc
{
    "shooter": {
        "max_draw_duration": 1,
        "max_launch_power": 1,
        "ammunition": {
            "entity": "minecraft:pig",
            "nbt": "{CustomName:'{\"text\":\"I am pig\"}'}"
        }
    }
}
```
[Back to top](#Shooter%20Tags)