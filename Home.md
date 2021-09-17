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

* Additionally, the `apply` entry can be an array. If so, it will pick a random identifier out of the list to use as it's model, similar to blockstate's random models. 
	* The entries of the `apply` array can be strings, such as `minecraft:stone`, or objects, such as `{"model":"minecraft:stone"}`.
	* When used as objects, you may also specify a <b>weight</b>. This value determines how likely it is for the specific model to be picked at random. 

* For example, 1 out of 5 blocks on average will pick the model `my_resource_pack:custom_stone`, and the rest of the time it will pick the second option.
```json
{
    "overrides": [
        {
            "when": {
                "coordinate_range": { "axis": "y", "min": -4, "max": 4 }
            },
            "apply": [
                "my_resource_pack:custom_stone",
                {"model":"my_resource_pack:custom_stone2","weight":4}
            ]
        }
    ]
}
```
