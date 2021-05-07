Here are some example items to referance.
| Table Of Contents                           |
| ------------------------------------------- |
| [ITEMS](#ITEMS)                             |
| - [New UI](#New-UI)                         |
| - [Carrot Thrower](#Carrot-Thrower)         |
| - [Sea Treasure Loot](#Sea-Treasure-Loot)   |
| - [Custom Block](#Custom-Block)             |
| - [Foods](#Foods)                           |
| - [Pocket Ender Chest](#Pocket-Ender-Chest) |
| [ENTITY](#ENTITY)                           |
| [OTHER](#OTHER)                             |

***
## ITEMS
### New UI
Simple custom UI interface. `new_ui`
#### Give Function
```mcfunction
function more_nbt:example_items/new_ui
```
#### Give Item Command
```mcfunction
give @p paper{moreNBT:{nbt_format:"IgnoreFormatOverride"},new_ui:{1:{display:{title:'{"text":"New UI | 1"}'},icon:{Name:'{"text":"Id = 1","italic":false,"color":"white"}',item:"minecraft:command_block",slot:0},buttons:[{Name:'{"text":"True","italic":false}',slot:13,clickEvent:{open_ui:{id:2},say:{text:"UI = true"}}},{Name: '{"text":"Close","italic":false}', custom_button:{item:"minecraft:barrier"},slot: 8, clickEvent: {say:{text:"UI = closed"},close_ui:true}}], fill_empty:{item:"minecraft:lime_stained_glass_pane"}},2:{display:{title:'{"text":"New UI | 2"}'},icon:{Name:'{"text":"Id = 2","italic":false,"color":"white"}',item:"minecraft:command_block",slot:0},buttons:[{Name:'{"text":"False","italic":false}',slot:13,clickEvent:{open_ui:{id:1},say:{text:"UI = false"}}},{Name: '{"text":"Close","italic":false}', custom_button:{item:"minecraft:barrier"},slot: 8, clickEvent: {say:{text:"UI = closed"},close_ui:true}}], fill_empty:{item:"minecraft:red_stained_glass_pane"}}}}
```
[Back to top](#)
#### NBT (in JSON format)
```jsonc
{
    "moreNBT": {
        "nbt_format": "IgnoreFormatOverride"
    },
    "new_ui": {
        "1": {
            "display": {
                "title": "{\"text\": \"New UI | 1\"}"
            },
            "icon": {
                "Name": "{\"text\": \"Id = 1\",\"italic\": false,\"color\": \"white\"}",
                "item": "minecraft:command_block",
                "slots": [
                    0
                ]
            },
            "buttons": [
                {
                    "Name": "{\"text\": \"True\",\"italic\": false}",
                    "slot": 13,
                    "clickEvent": {
                        "open_ui": {
                            "id": 2
                        },
                        "say": {
                            "text": "UI = true"
                        }
                    }
                },
                {
                    "Name": "{\"text\": \"Close\",\"italic\": false}",
                    "custom_button": {
                        "item": "minecraft:barrier",
                        "count": 1
                    },
                    "slot": 8,
                    "clickEvent": {
                        "say": {
                            "text": "UI = closed"
                        },
                        "close_ui": true
                    }
                }
            ],
            "fill_empty": {
                "item": "minecraft:lime_stained_glass_pane"
            }
        },
        "2": {
            "display": {
                "title": "{\"text\": \"New UI | 2\"}"
            },
            "icon": {
                "Name": "{\"text\": \"Id = 2\",\"italic\": false,\"color\": \"white\"}",
                "item": "minecraft:command_block",
                "slots": [
                    0
                ]
            },
            "buttons": [
                {
                    "Name": "{\"text\": \"False\",\"italic\": false}",
                    "slot": 13,
                    "clickEvent": {
                        "open_ui": {
                            "id": 1
                        },
                        "say": {
                            "text": "UI = false"
                        }
                    }
                },
                {
                    "Name": "{\"text\": \"Close\",\"italic\": false}",
                    "custom_button": {
                        "item": "minecraft:barrier",
                        "count": 1
                    },
                    "slot": 8,
                    "clickEvent": {
                        "say": {
                            "text": "UI = closed"
                        },
                        "close_ui": true
                    }
                }
            ],
            "fill_empty": {
                "item": "minecraft:red_stained_glass_pane"
            }
        }
    }
}
```
***

### Carrot Thrower
Will throw a carrot when you use the item. `on_use`, `damage_tool`, `durability`, `throwable`
#### Give Function
```mcfunction
function more_nbt:example_items/carrot_thrower
```
#### Give Item Command
```mcfunction
give @p carrot_on_a_stick{moreNBT:{nbt_format:"IgnoreFormatOverride"},display:{Name:'{"text":"Carrot Thrower","italic":false}',Lore:['{"text":"Right click to shoot stacks of carrots.","italic":false}']},damage_tool:{amount:1,break_sound:1b,disappears:1b},durability:{max_durability:9,display:{type:"customDurability",value:'{"translate":"Shots Left"}'}},throwable:{ammunition:{physics:1b,entity:"minecraft:item",nbt:[{Item:{Count:16b,id:"minecraft:carrot"}}]}},on_use:{play_sound:{target:"this",sound:"minecraft:entity.snowball.throw"}}}
```
#### NBT (in JSON format)
```jsonc
{
    // custom
    "moreNBT": {
        "nbt_format": "IgnoreFormatOverride"
    },
    // vanilla
    "display": {
        "Name": "{\"text\": \"Carrot Thrower\",\"italic\": false}",
        "Lore": [
            "{\"text\": \"Right click to shoot stacks of carrots.\",\"italic\": false}"
        ]
    },
    // custom
    "damage_tool": {
        "amount": 1,
        "break_sound": true,
        "disappears": true
    },
    // custom
    "durability": {
        "max_durability": 9,
        "display": {
            "type": "customDurability",
            "value": "{\"translate\": \"Shots Left\"}"
        }
    },
    // custom
    "throwable": {
        "ammunition": {
            "physics": true,
            "entity": "minecraft:item",
            "nbt": [
                {
                    "Item": {
                        "Count": 16,
                        "id": "minecraft:carrot"
                    }
                }
            ]
        }
    },
    // custom
    "on_use": {
        "play_sound": {
            "target": "this",
            "sound": "minecraft:entity.snowball.throw"
        }
    }
}
```
[Back to top](#)
***

### Sea Treasure Loot
will give you treasure loot, then remove the item. `on_use`
#### Give Function
```mcfunction
function more_nbt:example_items/sea_treasure_loot
```
#### Give Item Command
```mcfunction
give @p carrot_on_a_stick{moreNBT:{nbt_format:"IgnoreFormatOverride"},display:{Name:'{"text":"Sea Treasure Loot","italic":false}',Lore:['{"translate":"Click \'%s\' to open crate","italic":false,"with":[{"keybind":"key.use"}]}']},on_use:{loot:{target:"give",source:"loot",table:"minecraft:chests/shipwreck_treasure"},play_sound:{target:"this",sound:"minecraft:block.chest.open"},decrement_stack:{}}
```
#### NBT (in JSON format)
```jsonc
{
    // custom
    "moreNBT": {
        "nbt_format": "IgnoreFormatOverride"
    },
    // vanilla
    "display": {
        "Name": "{\"text\": \"Sea Treasure Loot\",\"italic\": false}",
        "Lore": [
            "{\"translate\":\"Click '%s' to open crate\",\"italic\": false,\"with\": [{\"keybind\": \"key.use\"}]}"
        ]
    },
    // custom
    "on_use": {
        "loot": {
            "target": "give",
            "source": "loot",
            "table": "minecraft:chests/shipwreck_treasure"
        },
        "play_sound": {
            "target": "this",
            "sound": "minecraft:block.chest.open"
        },
        "decrement_stack": {}
    }
}
```
[Back to top](#)
***

### Custom Block
Will place a custom block that when you break it will drop its custom block item, will say the message in chat, and will remove an additional item that doesn't matter the game mode. `BlockTag`
#### Give Function
```mcfunction
function more_nbt:example_items/custom_block
```
#### Give Item Command
```mcfunction
give @p armor_stand{moreNBT:{nbt_format:"IgnoreFormatOverride"},BlockTag:{id:"more_nbt:custom_block",material:"minecraft:slime_block",components:{on_break:{show_text:{tellraw:{target:"this",raw_text:'{"text":"asd"}'}},decrement_stack:{ignore_game_mode:true}}},loot:{ignore_gamemode:true,type:"minecraft:this"}}}
```
#### NBT (in JSON format)
```jsonc
{
    // custom
    "moreNBT": {
        "nbt_format": "IgnoreFormatOverride"
    },
    // custom
    "BlockTag": {
        "id": "more_nbt:custom_block",
        "material": "minecraft:slime_block",
        "components": {
            "on_break": {
                "show_text": {
                    "tellraw": {
                        "target": "this",
                        "raw_text": "{\"text\": \"asd\"}"
                    }
                },
                "decrement_stack": {
                    "ignore_game_mode": true
                }
            }
        },
        "loot": {
            "ignore_gamemode": true,
            "type": "minecraft:this"
        }
    }
}
```
[Back to top](#)
***

### Foods
- Glow Berrie's item will simply give you the glowing effect when consumed. `on_consume`
- Milk Carton item will give you a glass bottle with NBT data when you consume the item. `using_converts_to`
#### Give Function
```mcfunction
function more_nbt:example_items/foods
```
#### Give Item Command
Glow berries
```mcfunction
give @p glow_berries{moreNBT:{nbt_format:"IgnoreFormatOverride"},display:{Lore:['{"text":"They actually make you glow!","color":"gray","italic":false}']},food:{on_consume:{add_mob_effect:[{target:"@p",effect:"minecraft:glowing"}]}}}
```
Milk carton
```mcfunction
give @p potion{moreNBT:{nbt_format:"IgnoreFormatOverride"},CustomPotionColor:16777215,display:{Name:'{"text":"Milk Carton","italic":false}'},food:{using_converts_to:{id:"minecraft:glass_bottle",tag:{display:{Name:'{"text":"Empty Carton","italic":false}'}}}}}
```
#### NBT (in JSON format)
Glow berries
```jsonc
{
    // custom
    "moreNBT": {
        "nbt_format": "IgnoreFormatOverride"
    },
    // vanilla
    "display": {
        "Lore": [
            "{\"text\": \"They actually make you glow!\",\"color\": \"gray\",\"italic\": false}"
        ]
    },
    // custom
    "food": {
        "on_consume": {
            "add_mob_effect": [
                {
                    "target": "@p",
                    "effect": "minecraft:glowing"
                }
            ]
        }
    }
}
```
Milk carton
```jsoncc
{
    // custom
    "moreNBT": {
        "nbt_format": "IgnoreFormatOverride"
    },
    // vanilla
    "CustomPotionColor": 16777215,
    // vanilla
    "display": {
        "Name": "{\"text\": \"Milk Carton\",\"italic\": false}"
    },
    // custom
    "food": {
        "using_converts_to": {
            "id": "minecraft:glass_bottle",
            "tag": {
                "display": {
                    "Name": "{\"text\": \"Empty Carton\",\"italic\": false}"
                }
            }
        }
    }
}
```
[Back to top](#)
***

### Pocket Ender Chest
Will spawn a minecart with an ender chest inside that you can take and place items in your ender chest without having to place the block. `Inventory`
#### Give Function
```mcfunction
function more_nbt:example_items/pocket_ender_chest
```
#### Give Item Command
```mcfunction
give @p ender_chest{display:{Name:'{"text":"Pocket Ender Chest","italic":false}',Lore:['{"text":"Hold to summon pocket ender chest.","italic":false}']},moreNBT:{nbt_format:"IgnoreFormatOverride"},Inventory:{inventory_name:'{"translate":"container.enderchest"}',display_block:{Name:"minecraft:ender_chest"},can_be_siphoned_from:false,inventory_type:"chest",auto_save:{storage:"enderChest"}}}
```
#### NBT (in JSON format)
```jsonc
{
    // vanilla
    "display": {
        "Name": "{\"text\":\"Pocket Ender Chest\",\"italic\":false}",
        "Lore": [
            "{\"text\": \"Hold to summon pocket ender chest.\",\"italic\": false}"
        ]
    },
    // custom
    "moreNBT": {
        "nbt_format": "IgnoreFormatOverride"
    },
    // custom
    "Inventory": {
        "inventory_name": "{\"translate\": \"container.enderchest\"}",
        "display_block": {
            "Name": "minecraft:ender_chest"
        },
        "can_be_siphoned_from": false,
        "inventory_type": "chest",
        "auto_save": {
            "storage": "enderChest"
        }
    }
}
```
[Back to top](#)
***

# ENTITY
### Cave Light
#### Data Command
```mcfunction
data modify storage minecraft:entity entity.<entityID> set value {triggers:[{<trigger data>}]}
```
#### NBT (in JSON format)
```jsonc
{
    // custom
    "entity": {
        "player": {
            "triggers": [
                {
                    "type": "minecraft:condition",
                    "conditions": [],
                    "events": {
                        "add_mob_effect": [
                            {
                                "effect": "minecraft:night_vision",
                                "target": "this"
                            }
                        ]
                    }
                }
            ]
        }
    }
}
```

# OTHER
No other examples.