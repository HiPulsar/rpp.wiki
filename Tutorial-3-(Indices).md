In this tutorial, you'll learn more about indices, different ways to represent them and also how to apply rotations.

## About indices
Indices are basically numbers, which are assigned to each tile in a tileset.<br/>
<br/>
There are 256 tiles, which means there are 256 indices as well, from `0` to `255`. In rules there is one more special index `-1`, which indicates a tile outside of the map boundaries. We will make use of it in the next tutorial.

## In practice
In r++ there are 2 ways to represent such an index. We can either use an integer or coordinates:
```cpp
int index:1 = 17;
int index:2 = [1, 1];
```
In the example above, both indices have the same value.<br/>
<br/>
This is due to the conversion, which is another powerful feature of r++. Conversions take place, when 2 values of different types are used in the same expression. In this case, a coordinate is being converted to an integer and yields `17`.

> Note: _by design, coord is a data type used to represent a position in a tileset. Valid conversions to an int are in range from `[0, 0]` to `[15, 15]`, which is an equivalent of `0` to `255`. Any value out of this range can yield some unexpected result._

Being able to represent an index as a coord is very helpful, especially when you know in which row and column the tile is located. Just keep in mind, that the coordinates are numbered starting from `0`.

## Rotations
Another thing exclusive to indices are rotations. For convenience, r++ uses the exact same symbols, as the ones in the editor. Additionally `N` stands for no rotation.
> Note: _by default indices don't have any rotation, including `N`_

To rotate an index, we need to use already familiar operator `.`, followed by one of the rotations:<br/>
`V` `H` `R` `N` `VH` `VR` `HR` `VHR`.<br/>
<br/>
Let's have a look at some examples:
```cpp
int first = 1.V;
int second = first.VH;
int third = [1, 0].VHR;
```
All of the above variables store the same value/index, which is `1`. However their rotation differ. For `first` it's `V`, for `second` it's `VH` and for `third` it's `VHR`.<br/>
If you were to use them to create a rule, each would result in a different one. However if you were to compare them, they would be equal.