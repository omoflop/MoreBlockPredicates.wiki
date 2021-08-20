# Setup

 - In order to start using this mod, you must create a new folder within
   your target block's namespace, called `mbp`. 
	 -   In simpler terms, if you're modifying a block from vanilla, you'd place the folder in: `assets/minecraft/mbp`.


# Block Model Overrides
* In your pack's `mbp` folder, you can place block model overrides.
*  To create an override for a block, place `block_name.json` in the `mbp` folder.
	* For example, overriding a grass block would have a file named `grass_block.json`, placed in`assets/minecraft/mbp`.
* The contents of every block override file look like this:

```json5
{
    "overrides": [ 
        /* stuff here */
    ]
}
```
* The `overrides` array is what drives the model overrides, and each entry is a condition, with a result if it's true.
    * For example: This file replaces `minecraft:stone` with the model `minecraft:deepslate` when it's placed between y: 77 and y: 79.
```json
{
    "overrides": [
        {
            "when": {
                "coordinate_range": { "axis": "y", "min": 77, "max": 79 }
            },
            "apply": "minecraft:deepslate"
        }
    ]
}
```
