In this part we will go through all of the tests available in r++ for indices. You'll also learn about another switch and how it affects the automapper.

## Is
Tests whether the tile is one of the given tiles. We can check any amount of indices.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).Is(red, blue)
);
```
![](https://github.com/Aerll/rpp/blob/master/wiki/is.gif?raw=true)

## IsNot
Tests whether the tile is not any of the given tiles. We can check any amount of indices.<br/>
Example:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsNot(red, blue)
);
```
todo...

## IsEmpty
Tests whether the tile is an empty tile.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsEmpty()
);
```
todo...

## IsEmptyAt
todo...

## IsFull
Tests whether the tile is a non empty tile.
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsFull()
);
```
todo...

## IsFullAt
todo...

## IsOut
todo...

## IsNotOut
todo...

## IsEdge
todo...

## IsNotEdge
todo...

## IsNextTo
todo...

## IsNotNextTo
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