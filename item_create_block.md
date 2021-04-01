(Not added) This will place a custom block. Only works for `minecraft:armor_stand`
## Parameters
```
create_block - The root tag.
 ├ material: (string) The minecraft block to use. This will be overridden if custom_ui has been selected
 ├ drops_self: (bool) Will give you the same item back
 ├ CustomModelData: (int) opt Alternate CustomModelData for the block item. Will use the CustomModelData stored on the held item.
 └ custom_ui: (Not Functional) This will create a custom UI inside the placed block. Will be formatted similar to 'new_ui' tag.
  ├ button: A item inside the Inventory that will do stuff when you click on it.
  | ├ type: (string) Valid Strings: "toggle","button"
  | ├ Slot: (int) Where to place the button.
  | └ use: (?) ?
  └ filler: (obj array) Places a fake item that looks like the background.
```
[Back to top](#Create%20Block%20Tags)
## Example
```jsonc
{
    "create_block": {
        "material": "minecraft:bedrock",
        "drops_self": true,
        "CustomModelData": 12
    }
}
```
[Back to top](#Create%20Block%20Tags)