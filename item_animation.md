# W.I.P
Animated `CustomModelData` when held.
## Parameters
```
animation - The root tag.
 ├ looping: (bool) Make the animation run year round.
 ├ run: (int) The amount of times to run the animation. only if looping is false.
 ├ frametime: (int) The speed that it will flip through the models.
 └ frames: (int list) The CustomModelData integer to apply at that frame.
```
[Back to top](#Animation%20Tags%20*(W.I.P)*)
## Example
```jsonc
{
    "animation": {
        "looping": true,
        "frametime": 3,
        "frames": [
            1, 2, 3, 2
        ]
    }
}
```
[Back to top](#Animation%20Tags%20*(W.I.P)*)