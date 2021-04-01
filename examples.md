Examples have not been added yet.
## New UI
Simple UI interface.
### Give Function
```mcfunction
function more_nbt:example_items/new_ui
```
### Give Item Command
```mcfunction
give @p paper{moreNBT:{nbt_format:"IgnoreFormatOverride"},new_ui:{1:{display:{title:'{"text":"New UI | 1"}'},icon:{Name:'{"text":"Id = 1","italic":false,"color":"white"}',item:"minecraft:command_block",slot:0},buttons:[{Name:'{"text":"True","italic":false}',slot:13,clickEvent:{open_ui:{id:2},say:{text:"UI = true"}}},{Name: '{"text":"Close","italic":false}', custom_button:{item:"minecraft:barrier"},slot: 8, clickEvent: {say:{text:"UI = closed"},close_ui:true}}], fill_empty:{item:"minecraft:lime_stained_glass_pane"}},2:{display:{title:'{"text":"New UI | 2"}'},icon:{Name:'{"text":"Id = 2","italic":false,"color":"white"}',item:"minecraft:command_block",slot:0},buttons:[{Name:'{"text":"False","italic":false}',slot:13,clickEvent:{open_ui:{id:1},say:{text:"UI = false"}}},{Name: '{"text":"Close","italic":false}', custom_button:{item:"minecraft:barrier"},slot: 8, clickEvent: {say:{text:"UI = closed"},close_ui:true}}], fill_empty:{item:"minecraft:red_stained_glass_pane"}}}}
```
[Back to top](#)
## Carrot Thrower
Will throw a carrot when you use the item.
### Give Function
```mcfunction
function more_nbt:example_items/carrot_thrower
```
### Give Item Command
```mcfunction
give @p carrot_on_a_stick{moreNBT:{nbt_format:"IgnoreFormatOverride"},display:{Name:'{"text":"Carrot Thrower","italic":false}',Lore:['{"text":"Right click to shoot stacks of carrots.","italic":false}']},damage_tool:{amount:1,break_sound:1b,disappears:1b},durability:{max_durability:9,display:{type:"customDurability",value:'{"translate":"Shots Left"}'}},throwable:{ammunition:{physics:1b,entity:"minecraft:item",nbt:[{Item:{Count:16b,id:"minecraft:carrot"}}]}},on_use:{play_sound:{target:"this",sound:"minecraft:entity.snowball.throw"}}}
```
[Back to top](#)
## Sea Treasure Loot
will give you treasure loot, then remove the item
### Give Function
```mcfunction
function more_nbt:example_items/sea_treasure_loot
```
### Give Item Command
```mcfunction
give @p carrot_on_a_stick{moreNBT:{nbt_format:"IgnoreFormatOverride"},display:{Name:'{"text":"Sea Treasure Loot","italic":false}',Lore:['{"translate":"Click \'%s\' to open crate","italic":false,"with":[{"keybind":"key.use"}]}']},onUse:{loot:{target:"give",source:"loot",table:"minecraft:chests/shipwreck_treasure"},play_sound:{target:"this",sound:"minecraft:block.chest.open"},decrement_stack:{gamemode:["all"]}}}
```
[Back to top](#)