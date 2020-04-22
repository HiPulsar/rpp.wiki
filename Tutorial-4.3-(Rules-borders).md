In this tutorial you'll learn about the functions used to easily automap borders. At the end, we will try to recreate the original _grass_main_ automapper for _Grass_.

## Walls and corners
In r++ there are 3 functions, that we will be using to create rules for all possible borders:
* `IsWall(array int)` tests whether a tile is a wall. Possible values: `top` `right` `bottom` `left`. _Values can be combined._
* `IsOuterCorner(array int)` tests whether a tile is an outer corner. Possible values: `topLeft` `topRight` `bottomRight` `bottomLeft`. _Values can be combined._
* `IsInnerCorner(array int)` tests whether a tile is an inner corner. Possible values: `topLeft` `topRight` `bottomRight` `bottomLeft`. _Values can be combined._

All of these functions can be combined to handle some other exotic cases. We will talk about this in more detail, later in this tutorial. For now we will focus on each of them individually.

## IsWall
`IsWall` is a function, that generates a pos rule for the following tiles:

![](https://github.com/Aerll/rpp/blob/master/wiki/walls.png)

Here's an example of a ruleset, that removes all of the blue squares:
```cpp
Insert(0).If(IndexAt([0, 0]).IsWall(top));
Insert(0).If(IndexAt([0, 0]).IsWall(right));
Insert(0).If(IndexAt([0, 0]).IsWall(bottom));
Insert(0).If(IndexAt([0, 0]).IsWall(left));
```

## IsOuterCorner
`IsOuterCorner` is a function, that generates a pos rule for the following tiles:

![](https://github.com/Aerll/rpp/blob/master/wiki/outer_corner.png)

Here's an example of a ruleset, that removes all of the blue squares:
```cpp
Insert(0).If(IndexAt([0, 0]).IsOuterCorner(topLeft));
Insert(0).If(IndexAt([0, 0]).IsOuterCorner(topRight));
Insert(0).If(IndexAt([0, 0]).IsOuterCorner(bottomRight));
Insert(0).If(IndexAt([0, 0]).IsOuterCorner(bottomLeft));
```

## IsInnerCorner
`IsInnerCorner` is a function, that generates a pos rule for the following tiles:

![](https://github.com/Aerll/rpp/blob/master/wiki/inner_corner.png)

Here's an example of a ruleset, that removes all of the blue squares:
```cpp
Insert(0).If(IndexAt([0, 0]).IsInnerCorner(topLeft));
Insert(0).If(IndexAt([0, 0]).IsInnerCorner(topRight));
Insert(0).If(IndexAt([0, 0]).IsInnerCorner(bottomRight));
Insert(0).If(IndexAt([0, 0]).IsInnerCorner(bottomLeft));
```

## Combining
Great thing about `IsWall`, `IsOuterCorner` and `IsInnerCorner`, is that we can freely combine them to handle more complex cases. Of course such combination must be logically correct, otherwise you will end up with some unexpected results. For example a tile cannot be a `topLeft` inner corner and outer corner, at the same time.<br/>
<br/>
Let's have a look at the following case:

![](https://github.com/Aerll/rpp/blob/master/wiki/dbl_walls.png)

As you can see, the blue squares are basically a combination of a `left` and a `right` wall, which means, that we will need to check both of them. In order to do that, we write:
```cpp
Insert(0).If(IndexAt([0, 0]).IsWall(left, right));
```

Now let's have a look at some more complex case:

![](https://github.com/Aerll/rpp/blob/master/wiki/wall_dbl_inner_corner.png)

This blue square is a combination of a `right` wall and a `topLeft` and a `bottomLeft` inner corner. Similarly to previous example, we need to check all of these. A rule for that, looks like this:
```cpp
Insert(0).If(IndexAt([0, 0]).IsWall(right).IsInnerCorner(topLeft, bottomLeft));
```

The same logic applies to every other case.

## Example
In this example we will recreate one of the _grass_main_ automappers.<br/>
<br/>
Let's start with walls. First we declare all of the tiles that we need:
```cpp
int w:top = 16;
int w:right = 17;
int w:bottom = 18;
int w:left = 19;
```
And create a rule for each of them:
```cpp
Insert(w:top).If(IndexAt([0, 0]).IsWall(top));
Insert(w:right).If(IndexAt([0, 0]).IsWall(right));
Insert(w:bottom).If(IndexAt([0, 0]).IsWall(bottom));
Insert(w:left).If(IndexAt([0, 0]).IsWall(left));
```
The same applies to outer corners:
```cpp
int oc:topLeft = 32;
int oc:topRight = 33;
int oc:bottomRight = 34;
int oc:bottomLeft = 35;

Insert(oc:topLeft).If(IndexAt([0, 0]).IsOuterCorner(topLeft));
Insert(oc:topRight).If(IndexAt([0, 0]).IsOuterCorner(topRight));
Insert(oc:bottomRight).If(IndexAt([0, 0]).IsOuterCorner(bottomRight));
Insert(oc:bottomLeft).If(IndexAt([0, 0]).IsOuterCorner(bottomLeft));
```
And inner corners:
```cpp
int ic:topLeft = 48;
int ic:topRight = 49;
int ic:bottomRight = 50;
int ic:bottomLeft = 51;

Insert(ic:topLeft).If(IndexAt([0, 0]).IsInnerCorner(topLeft));
Insert(ic:topRight).If(IndexAt([0, 0]).IsInnerCorner(topRight));
Insert(ic:bottomRight).If(IndexAt([0, 0]).IsInnerCorner(bottomRight));
Insert(ic:bottomLeft).If(IndexAt([0, 0]).IsInnerCorner(bottomLeft));
```
And that's it, our automapper is ready.

## Full code
```cpp
#include "base.r"
#tileset "grass_main"

AutoMapper("GrAss");
NewRun();

int w:top = 16;
int w:right = 17;
int w:bottom = 18;
int w:left = 19;

Insert(w:top).If(IndexAt([0, 0]).IsWall(top));
Insert(w:right).If(IndexAt([0, 0]).IsWall(right));
Insert(w:bottom).If(IndexAt([0, 0]).IsWall(bottom));
Insert(w:left).If(IndexAt([0, 0]).IsWall(left));

int oc:topLeft = 32;
int oc:topRight = 33;
int oc:bottomRight = 34;
int oc:bottomLeft = 35;

Insert(oc:topLeft).If(IndexAt([0, 0]).IsOuterCorner(topLeft));
Insert(oc:topRight).If(IndexAt([0, 0]).IsOuterCorner(topRight));
Insert(oc:bottomRight).If(IndexAt([0, 0]).IsOuterCorner(bottomRight));
Insert(oc:bottomLeft).If(IndexAt([0, 0]).IsOuterCorner(bottomLeft));

int ic:topLeft = 48;
int ic:topRight = 49;
int ic:bottomRight = 50;
int ic:bottomLeft = 51;

Insert(ic:topLeft).If(IndexAt([0, 0]).IsInnerCorner(topLeft));
Insert(ic:topRight).If(IndexAt([0, 0]).IsInnerCorner(topRight));
Insert(ic:bottomRight).If(IndexAt([0, 0]).IsInnerCorner(bottomRight));
Insert(ic:bottomLeft).If(IndexAt([0, 0]).IsInnerCorner(bottomLeft));
```