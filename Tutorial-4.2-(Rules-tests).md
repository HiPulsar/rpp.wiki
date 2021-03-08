In this part we will go through all of the tests available in r++ for indices. You'll also learn about another switch and how it affects the automapper.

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
Tests whether the tile is empty.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsEmpty()
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isempty.gif?raw=true)<br/>

## IsEmptyAt
Tests whether the tiles around are empty. We can choose out of 8 positions and freely combine them: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsEmptyAt(top, left, bottomRight)
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isemptyat.gif?raw=true)<br/>

## IsFull
Tests whether the tile is not empty.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsFull()
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isfull.gif?raw=true)

## IsFullAt
Tests whether the tiles around are not empty. We can choose out of 8 positions and freely combine them: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsFullAt(top, left, bottomRight)
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/isfullat.gif?raw=true)

## IsOut
Tests whether the tile is outside of the map boundaries.
```cpp
Insert(green).If(
    IndexAt([-1, -1]).IsOut()
).NoDefaultPosRule();
```
todo...

## IsNotOut
Tests whether the tile is not outside of the map boundaries.
```cpp
Insert(green).If(
    IndexAt([0, -1]).IsNotOut()
).NoDefaultPosRule();
```
todo...

## IsEdge
Tests whether the tile is on the edge of the map. We can choose 1 out of 8 edges: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsEdge(top)
).NoDefaultPosRule();
```
todo...

## IsNotEdge
Tests whether the tile is not on any of the given edges of the map. We can choose out of 8 edges and freely combine them: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNotEdge(top, left, bottomRight)
).NoDefaultPosRule();
```
todo...

## IsNextTo
Tests whether the tile is adjacent to one of the given tiles. Diagonals aren't included.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNextTo(red, blue)
);
```
todo...

## IsNotNextTo
Tests whether the tile is not adjacent to any of the given tiles. Diagonals aren't included.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNotNextTo(red, blue)
);
```
todo...

## IsWall
todo...

## IsOuterCorner
todo...

## IsInnerCorner
todo...

## Overriding layer
This is the last switch, that we haven't talked about yet. It looks like this:
```cpp
OverrideLayer();
```
This switch is used for runs, therefore if we want to use it, we need to do so after creating a new run:
```cpp
NewRun();
OverrideLayer();
```
Ok so, what does it do? In short, it tells the automapper to modify the original layer. Normally, every automapper creates a copy of the layer before each run. Tests are running on the original layer, but the copy is modified. After the run, original layer is replaced with the automapped copy.<br/>
<br/>
I don't expect you to understand this, but worry not, we'll now try some examples, to see how the automapper behaves with and without overriding switch.

todo...