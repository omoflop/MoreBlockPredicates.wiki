### Summary 
Tests if a block X,Y,Z amount of blocks away from this block, matches a given block. Optionally, you can include states.

***
### Object info

Identifier: `adjacent_block`

Arguments: 
* state: `String`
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