# item_events
These tags are held inside item trigger events. see [Trigger Events](item_trigger_events "Open `item_trigger_events`").
## Table Of Contents
- [Parameters](#Parameters)
- [Examples](#Examples)
- [Experimental Parameters](#Experimental%20Parameters)
- [Experimental Examples](#Experimetal%20Examples)
## Parameters
```
cooldown: (obj) Only for `on_use` trigger. Will have a cooldown to prevent spamming
 └ value: (int) The amount of delay/cooldown. in ticks (sec * 20 = ticks)

add_mob_effect: (obj list) Will give the target the selected effect(s).
 ├ target: (string) The target context to execute against.
 ├ effect: (string) the Minecraft effect
 └ showIcon: (boolean) When true it will show the particles (default: true)

remove_mob_effect: (obj list) Will remove the target the selected effect(s)
 ├ target: (string) The target context to execute agenst.
 └ effect: (string) the minecraft effect.

die - will kill the target
 └ target: (string) The target context to execute against.

transform_item - replace the currently held item with the new determined item.
 └ transform: (string) The item ID that will be replaced.

item - This will copy and move the item to the new selected slot.
 ├ type: (enum) The type of entity to execute at. `block` or `entity`
 ├ slot: (enum) The slot to execute at. `container.<0-26>`, `armor.<head|chest|legs|feet>`, or `weapon.<mainhand|offhand>`
 ├ pos: [x, y, z] type=block. The location of the block. Only supports [0,-1,0]
 └ copy: Copy data from a source.
   ├ type: (enum) The type of entity to copy from. `block` or `entity`
   ├ pos: [x, y, z] type=block. The location of the block. Only supports [0,-1,0]
   └ slot: (enum) The slot to copy from. `container.<0-26>`, `armor.<head|chest|legs|feet>`, or `weapon.<mainhand|offhand>`

merge_data - will apply the data to the item.
 ├ CustomModelData: replaces the old tag with one stated in `value`.
 | └ value: (int) value it will replace
 ├ Damage: replaces the old tag with one stated in `value`.
 | └ value: (int) value it will replace
 ├ HideFlags: replaces the old tag with one stated in `value`.
 | └ value: (int) value it will replace
 └ Unbreakable: replaces the old tag with one stated in `value`.
   └ value: (int) value it will replace

show_text - holds text-related objects.
 ├ clear: clears title, subtitle, and actionbar
 | └ target: (string) The target context to execute against.
 ├ say: says the message in chat
 | └ text: (string) The message to display.
 ├ tellraw: says the formattable message in chat
 | ├ target: (string) The target context to execute against.
 | └ raw_text: (string) The JSON Formatted text to show.
 ├ title: text in front of a screen
 | ├ target: (string) The target context to execute against.
 | └ raw_text: (string) The JSON Formatted text to show.
 ├ subtitle: text below the title
 | ├ target: (string) The target context to execute against.
 | └ raw_text: (string) The JSON Formatted text to show.
 └ actionbar: text above Hotbar
   ├ target: (string) The target context to execute against.
   └ raw_text: (string) The JSON Formatted text to show.

decrement_stack - removes one item from the stack.
 └ ignore_game_mode: (boolean) If true  (default: false)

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
 └ amount: (int) How many half hearts to apply to the target.

reload - will reload the server. If it is a modded server it will run reload confirm.
 └ confirm: (bool) Must be set to true for it to reload the server. (default: false)

random - will output a random number from the min and max numbers.
 ├ min: (int) The minimum number to use. Must be less than max.
 ├ max: (int) The maximum number to use. Must be more than min.
 └ result: (int) This is the output integer. (SelectedItem.tag.<trigger event>.random.result)

summon - Summon an entity with optional nbt data.
 ├ placement: (string) How to place the entity. This may change. Valid strings: "ON_PLAYER","ON_BLOCK"
 ├ entity: (string) The entity to summon.
 └ nbt: (array) opt nbt that the entity has.

structure - places a structure
 ├ structure_name: (string) The structure to place. (default: more_nbt:test)
 ├ pos: (int array) The position/ offset of the structure. using the schema [x, y, z] (default:[0,1,0])
 ├ ignoreEntities: (bool) opt place entities that are stored in the structure file. (default: false)
 └ powered: (bool) opt This will make the structure automatically load when the item is used. if false it will place the structure block. (default: true)
```
[Back to top](#)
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
run_command - (not working) will run the command or commands.
 ├ command: (string) The command to run.
 └ command: (string array) The command to run.
```
[Back to top](#)
## Examples
### `cooldown`
```jsonc
{
    "cooldown": {
        "value": 20
    }
}
```
### `add_mob_effect`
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
### `remove_mob_effect`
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
### `die`
```jsonc
{
    "die": {
        "target": "this"
    }
}
```
### `transform_item`
```jsonc
{
    "transform_item": {
        "transform": "minecraft:paper"
    }
}
```
### `item`
```jsonc
{
    "item":{
        "type":"entity",
        "slot":"armor.head",
        "copy":{
            "type":"entity",
            "slot":"weapon.mainhand"
        }
    }
}
```
```jsonc
{
    "item":{
        "type":"block",
        "pos": [0, -1, 0],
        "slot":"container.0",
        "copy":{
            "type":"block",
            "pos": [0, -1, 0],
            "slot":"container.0"
        }
    }
}
```
### `merge_data`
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
### `show_text`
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
### `decrement_stack`
```jsonc
{
    "decrement_stack": {
        "ignore_game_mode": true
    }
}
```
### `play_sound`
```jsonc
{
    "play_sound": {
        "target": "this",
        "sound": "minecraft:block.barrel.open"
    }
}
```
#### Supported sounds
| Sound                                    |
| :--------------------------------------- |
| minecraft:entity.snowball.throw          |
| minecraft:entity.egg.throw               |
| minecraft:entity.arrow.shoot             |
| minecraft:entity.ender_dragon.shoot      |
| minecraft:entity.ender_pearl.throw       |
| minecraft:entity.experience_bottle.throw |
| minecraft:entity.ender_eye.launch        |
| minecraft:entity.firework_rocket.launch  |
| minecraft:entity.llama.spit              |
| minecraft:entity.wither.shoot            |
| minecraft:item.firecharge.use            |
| minecraft:block.chest.close              |
| minecraft:block.chest.locked             |
| minecraft:block.chest.open               |
| minecraft:block.ender_chest.close        |
| minecraft:block.ender_chest.open         |
| minecraft:block.barrel.close             |
| minecraft:block.barrel.open              |

#### Supported Sounds (COMING SOON!)
| Sound                                    |
| :--------------------------------------- |
| minecraft:item.armor.equip_chain         |
| minecraft:item.armor.equip_diamond       |
| minecraft:item.armor.equip_elytra        |
| minecraft:item.armor.equip_generic       |
| minecraft:item.armor.equip_gold          |
| minecraft:item.armor.equip_iron          |
| minecraft:item.armor.equip_leather       |
| minecraft:item.armor.equip_netherite     |
| minecraft:item.armor.equip_turtle        |

### `score`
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
### `damage`
```jsonc
{
    "damage": {
        "target": "this",
        "type": "EFFECT",
        "amount": 2
    }
}
```
### `reload`
```jsonc
{
    "reload": {
        "confirm": true
    }
}
```
### `random`
```jsonc
{
    "random": {
        "min": 0,
        "max": 10,
        "result": 5
    }
}
```
### `summon`
```jsonc
{
    "summon": {
        "placement": "ON_PLAYER",
        "entity": "minecraft:pig",
        "nbt": "{CustomName:'{\"text\":\"Summoned Entity\"}'}"
    }
}
```
### `structure`
```jsonc
{
    "structure": {
        "structure_name": "minecraft:village/small_house",
        "pos": [0,-1,0],
        "ignoreEntities": true
    }
}
```
[Back to top](#)

## Experimetal Examples
### `loot`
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
### `set_block`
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
### `run_command`
```jsonc
{
    "run_command": {
        "command": "give @p diamond_block"
    }
}
```
[Back to top](#)