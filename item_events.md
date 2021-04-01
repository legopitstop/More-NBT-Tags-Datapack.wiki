These tags are held inside item trigger events. see [Trigger Events](item_trigger_events.md "Open `item_trigger_events.md`").
## Table Of Contents
- [Parameters](#Parameters)
- [Examples](#Examples)
- [Experimental Parameters](#Experimental%20Parameters)
- [Experimental Examples](#Experimetal%20Examples)
## Parameters
```
add_mob_effect: (obj list) Will give the target the selected effect(s).
 ├ target: (string) The target context to execute agenst.
 ├ effect: (string) the minecraft effect
 └ showIcon: (boolean) When true it wil show the partiles (default: true)

remove_mob_effect: (obj list) Will remove the target the selected effect(s)
 ├ target: (string) The target context to execute agenst.
 └ effect: (string) the minecraft effect.

die - will kill the target
 └ target: (string) The target context to execute agenst.

transform_item - replace the current held item with the new determined item.
 └ transform: (string) The item ID that will be replaced.

replaceitem - This will copy and move the item to the new selected slot.
 ├ slot: (sting) This is the slot the item will end up in.
 └ replace: (bool) If false it will check to see if their already is an item in that slot. (default: true)

merge_data - will apply the data to the item.
 ├ CustomModelData: replaces old tag with one stated in `value`.
 | └ value: (int) value it will replace
 ├ Damage: replaces old tag with one stated in `value`.
 | └ value: (int) value it will replace
 ├ HideFlags: replaces old tag with one stated in `value`.
 | └ value: (int) value it will replace
 └ Unbreakable: replaces old tag with one stated in `value`.
   └ value: (int) value it will replace

show_text - holds text related objects.
 ├ clear: clears title, subtitle, and actionbar
 | └ target: (string) The target context to execute against.
 ├ say: says message in chat
 | └ text: (string) The message to display.
 ├ tellraw: says formattable message in chat
 | ├ target: (string) The target context to execute against.
 | └ raw_text: (string) The JSON Formatted text to show.
 ├ title: text infront of screen
 | ├ target: (string) The target context to execute against.
 | └ raw_text: (string) The JSON Formatted text to show.
 ├ subtitle: text below title
 | ├ target: (string) The target context to execute against.
 | └ raw_text: (string) The JSON Formatted text to show.
 └ actionbar: text above hotbar
   ├ target: (string) The target context to execute against.
   └ raw_text: (string) The JSON Formatted text to show.

decrement_stack - removes one item from the stack.
 └ gamemode: (string array) A list of gamemodes that will remove the item. Put "all" for all gamemodes.

play_sound - will play the sound.
 ├ target: (string) The target context to execute against.
 └ sound: (string) The sound to play. Only some are currently supported.

score - add, remove, set scores on a scoreboard.
 ├ add: adds score
 | ├ name: (string) The target context to execute against.
 | ├ objective: (string) Objective. Must be "score.test#" 0-9.
 | └ amount: (int) How much to add to the score
 ├ set: sets score
 | ├ name: (string) The target context to execute against.
 | ├ objective: (string) Objective. Must be "score.test#" 0-9.
 | └ amount: (int) What to set the score to
 └ remove: removes score
   ├ name: (string) The target context to execute against.
   ├ objective: (string) Objective. Must be "score.test#" 0-9.
   └ amount: (int) How much to remove.

damage - will deal damage to the target.
 ├ target: (string) The target context to execute against.
 ├ type: (string) The way to apply the damage: "EFFECT", "ARROW".
 └ amount: (int) How many half hearts to apply to target.

reload - will reload the server. It it is a modded server it will run reload confirm.
 └ confirm: (bool) Must be set to true for it to reload server. (default: false)

random - will output a random number from the min and max numbers.
 ├ min: (int) The minium number to use. Must be less than max.
 ├ max: (int) The maxium number to use. Must be more than min.
 └ result: (int) This is the output integer. (SelectedItem.tag.<trigger event>.random.result)

summon - Summon an entity with optional nbt data.
 ├ placement: (string) How to place the entity. This may change. Valid strings: "ON_PLAYER","ON_BLOCK"
 ├ entity: (string) The entity to summon.
 └ nbt: (array) opt nbt that the entity has.

structure - places a structure
 ├ structure_name: (string) The structure to place. (default: more_nbt:test)
 ├ pos: (int array) The position/ offset of the structure. using the schema [x, y, z] (default:[0,1,0])
 ├ ignoreEntities: (bool) opt place entities that are stored in the structure file. (default: false)
 └ powered: (bool) opt This will make the structure automatcily load when the item is used. if false it will place the structure block. (default: true)
```
[Back to top](#Item%20Event%20Tags%20*(W.I.P)*)
## Experimental Parameters
```
loot - Get the loot from a loot table.
 ├ target: (string) How to get the resulting items. Valid strings: "spawn","give"
 ├ source: (string) Where to get the loot from. Valid strings: "loot","kill"
 ├ table: (string) The loot table to use. When source=loot.
 └ entity: The loot table to use. When source=kill.
   ├ sort: (string) Where to look for the entity. Valid strings: "nearest".
   └ type: (string) Entity to look for. Excepts all entities.
set_block - Set a block with optional data.
 ├ block_type: (string) The block to place
 ├ pos: (int array) Offset on where to place the block
 ├ nbt: (obj array) Nbt data to apply to the block.
 └ blockstate: (string array) block state to apply to the block.
run_command - (not working) will run the command or 
commands.
 ├ command: (string) The command to run.
 └ command: (string array) The command to run.
```
[Back to top](#Item%20Event%20Tags%20*(W.I.P)*)
## Examples
`add_mob_effect`
```jsonc
{
    "add_mob_effect": [
        {
            "target": "this",
            "effect": "minecraft:luck",
            "showIcon": false
        }
    ]
}
```
`remove_mob_effect`
```jsonc
{
    "remove_mob_effect": [
        {
            "target": "this",
            "effect": "minecraft:luck"
        }
    ]
}
```
`die`
```jsonc
{
    "die": {
        "target": "this"
    }
}
```
`transform_item`
```jsonc
{
    "transform_item": {
        "transform": "minecraft:paper"
    }
}
```
`replaceitem`
```jsonc
{
    "replaceitem": {
        "slot": "armor.head",
        "replace": false
    }
}
```
`merge_data`
```jsonc
{
    "merge_data": {
        "CustomModelData": {
            "value": 1
        },
        "Damage": {
            "value": 1
        },
        "HideFlags": {
            "value": 34
        },
        "Unbreakable": {
            "value": 1
        }
    }
}
```
`show_text`
```jsonc
{
    "show_text": {
        "clear": {
            "target": "this"
        },
        "say": {
            "text": "<message to display>"
        },
        "tellraw": {
            "target": "this",
            "raw_text": "{\"text\":\"<message to display>\"}"
        },
        "title": {
            "target": "this",
            "raw_text": "{\"text\":\"<message to display>\"}"
        },
        "subtitle": {
            "target": "this",
            "raw_text": "{\"text\":\"<message to display>\"}"
        },
        "actionbar": {
            "target": "this",
            "raw_text": "{\"text\":\"<message to display>\"}"
        }
    }
}
```
`decrement_stack`
```jsonc
{
    "decrement_stack": {
        "gamemode": [
            "survival"
        ]
    }
}
```
`play_sound`
```jsonc
{
    "play_sound": {
        "target": "this",
        "sound": "minecraft:block.barrel.open"
    }
}
```
`score`
```jsonc
{
    "score": {
        "add": {
            "name": "@p",
            "objective": "score.test0",
            "amount": 1
        },
        "set": {
            "name": "@p",
            "objective": "score.test0",
            "amount": 1
        },
        "remove": {
            "name": "@p",
            "objective": "score.test0",
            "amount": 1
        }
    }
}
```
`damage`
```jsonc
{
    "damage": {
        "target": "this",
        "type": "EFFECT",
        "amount": 2
    }
}
```
`reload`
```jsonc
{
    "reload": {
        "confirm": true
    }
}
```
`random`
```jsonc
{
    "random": {
        "min": 0,
        "max": 10,
        "result": 5
    }
}
```
`summon`
```jsonc
{
    "summon": {
        "placement": "ON_PLAYER",
        "entity": "minecraft:pig",
        "nbt": "{CustomName:'{\"text\":\"Summoned Entity\"}'}"
    }
}
```
`structure`
```jsonc
{
    "structure": {
        "structure_name": "minecraft:village/small_house",
        "pos": [0,-1,0],
        "ignoreEntities": true
    }
}
```
[Back to top](#Item%20Event%20Tags%20*(W.I.P)*)

## Experimetal Examples
`loot`
```jsonc
{
    "loot": { // gives the player the loot from loot_tables file.
        "target": "give",
        "source": "loot",
        "table": "minecraft:chest/empty"
    },
    "loot": { // gives the player the loot when you kill the nearest pig.
        "target": "give",
        "source": "kill",
        "entity": {
            "type": "minecraft:pig",
            "sort": "nearest"
        }
    }
}
```
`set_block`
```jsonc
{
    "set_block": {
        "block_type": "minecraft:barrel",
        "pos": [0, 0, 0],
        "nbt": "{CustomName:'{\"text\":\"Renamed Barrel\"}'}",
        "blockstate": ["facing=north"]
    }
}
```
`run_command`
```jsonc
{
    "run_command": {
        "command": "give @p diamond_block"
    }
}
```
[Back to top](#Item%20Event%20Tags%20*(W.I.P)*)