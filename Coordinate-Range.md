### Summary 
Tests if the block is placed between a range of coordinates, on a specific axis.

***
### Object info

Identifier: `coordinate_range`

Arguments: 
* axis: `String`
  * Valid entries: `"x"`, `"y"`, or `"z"`
* min: `int`
* max: `int`

***

### Example usage: 
```json
"coordinate_range": { 
  "axis": "y", 
  "min": 77, 
  "max": 79 
}
```
*Tests if the block is placed between y:77 and y:79*