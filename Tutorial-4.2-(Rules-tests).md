In this part we will go through all of the tests available in r++ for indices and finish it off with an example, that utilizes some of them.

## Is
Tests whether the tile is one of the given tiles. We can check any amount of indices.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).Is(red, blue)
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/is.gif?raw=true)<br/>
We can also use a special value `this`, which refers to each tile given to `Insert`:
```cpp
Insert(green, blue, red).If(
    IndexAt([-1, 0]).Is(this)
);
```
This line is an equivalent of:
```cpp
Insert(green).If(IndexAt([-1, 0]).Is(green));
Insert(blue).If(IndexAt([-1, 0]).Is(blue));
Insert(red).If(IndexAt([-1, 0]).Is(red));
```

## IsNot
Tests whether the tile is not any of the given tiles. We can check any amount of indices.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNot(red, blue)
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isnot.gif?raw=true)<br/>
We can also use a special value `this`, which refers to each tile given to `Insert`:
```cpp
Insert(green, blue, red).If(
    IndexAt([-1, 0]).IsNot(this)
);
```
This line is an equivalent of:
```cpp
Insert(green).If(IndexAt([-1, 0]).IsNot(green));
Insert(blue).If(IndexAt([-1, 0]).IsNot(blue));
Insert(red).If(IndexAt([-1, 0]).IsNot(red));
```

## IsEmpty
Tests whether the tile is empty.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsEmpty()
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isempty.gif?raw=true)<br/>

## IsEmptyAt
Tests whether the tiles around are empty. We can choose out of 8 positions and freely combine them: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsEmptyAt(top, left, bottomRight)
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isemptyat.gif?raw=true)<br/>

## IsFull
Tests whether the tile is not empty.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsFull()
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isfull.gif?raw=true)

## IsFullAt
Tests whether the tiles around are not empty. We can choose out of 8 positions and freely combine them: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsFullAt(top, left, bottomRight)
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isfullat.gif?raw=true)

## IsOut
Tests whether the tile is outside of the map boundaries.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, -1]).IsOut()
).NoDefaultPosRule();
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isout.gif?raw=true)

## IsNotOut
Tests whether the tile is not outside of the map boundaries.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, -1]).IsNotOut()
).NoDefaultPosRule();
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isnotout.gif?raw=true)

## IsEdge
Tests whether the tile is on the edge of the map. We can choose 1 out of 8 edges: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsEdge(top)
).NoDefaultPosRule();
```
todo...

## IsNotEdge
Tests whether the tile is not on any of the given edges of the map. We can choose out of 8 edges and freely combine them: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNotEdge(top, left, bottomRight)
).NoDefaultPosRule();
```
todo...

## IsNextTo
Tests whether the tile is adjacent to one of the given tiles. Diagonals aren't included.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNextTo(red, blue)
);
```
todo...

## IsNotNextTo
Tests whether the tile is not adjacent to any of the given tiles. Diagonals aren't included.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNotNextTo(red, blue)
);
```
todo...

## IsWall
Tests whether the tile is a wall. We can choose out of 4 orientations and freely combine them: `top`, `left`, `bottom`, `right`. We can also combine this test with `IsOuterCorner()` and `IsInnerCorner()`.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsWall(top)
);
```
todo...

## IsOuterCorner
Tests whether the tile is an outer corner. We can choose out of 4 orientations and freely combine them: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`. We can also combine this test with `IsWall()` and `IsInnerCorner()`.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsOuterCorner(topLeft)
);
```
todo...

## IsInnerCorner
Tests whether the tile is an inner corner. We can choose out of 4 orientations and freely combine them: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`. We can also combine this test with `IsWall()` and `IsOuterCorner()`.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsInnerCorner(topLeft)
);
```
todo...

## Combining border tests
We can combine `IsWall`, `IsOuterCorner`, `IsInnerCorner` and all of their values together, in order to handle some more extreme cases.<br/>
<br/>
If we want to test for an **I** shape, we will see that it's a combination of 2 walls:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsWall(left, right)
);
```
todo...<br/>
If we want to test for a corner of an **L** shape, we will see that it's a combination of an inner corner and outer corner:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsOuterCorner(bottomLeft).IsInnerCorner(topRight)
);
```
todo...<br/>
If we want to test a connection point of a **T** shape, we will see that it's a combination of a wall and 2 inner corners:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsWall(top).IsInnerCorner(bottomLeft, bottomRight)
);
```
todo...<br/>

## Example

## Full code
