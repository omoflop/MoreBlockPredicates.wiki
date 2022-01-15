### Summary 
Tests if a block X,Y,Z amount of blocks away from this block, matches a given block. Optionally, you can include states, tags, and a few extra properties.

***
### Object info

Identifier: `adjacent_block`

Arguments: 
* state: `String` *(Optional)*
* is_solid: `boolean` *(Optional)*
* is_transparent: `boolean` *(Optional)*
* is_full_block: `boolean` *(Optional)*

* offset: `Vector3` 
***

### Example usage: 
```json
"adjacent_block": {
  "state": "minecraft:dirt",
  "offset": { "x": 0, "y": -1, "z": 0 }
}
```
*Tests if the block below is dirt.*


```json
"adjacent_block": {
  "is_transparent": false,
  "offset": { "x": 0, "y": -1, "z": 0 }
}
```
*Tests if the block below is not transparent*