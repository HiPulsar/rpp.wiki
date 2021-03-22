In this tutorial we will go through all of the tests for objects. At the end, we will try to write a pretty complex automapper, which makes use of some of the tests.

## Object
You can think of this function as a replacement for `IndexAt`. Unlike `IndexAt` however, this function doesn't take any coordinates. This is simply because it wouldn't make any sense. We will be using it to write tests for objects in the exact same way as we did up until now.<br/>
<br/>
Example:
```javascript
InsertObject(:2x2).If(
    Object().HasSpace()
);
```
Here `Object` refers to each object we're inserting. In our case it's `red:2x2`.

## HasSpace
Tests whether there is enough space to place the object.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().HasSpace().IsNotOverlapping(green:2x2)
);

preset.FillObjects(green:2x2);
```
todo...

## Fits
Tests whether the object fits perfectly into a shape.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().Fits().IsNotOverlapping(green:2x2)
);

preset.FillObjects(green:2x2);
```
todo...

## IsOver
Tests whether the object is over any of the given objects. This function only compares anchors.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsOver(blue:2x2)
);

preset.FillObjects(green:2x2);
```
todo...

## IsEdge
Tests whether the object is on the edge of the map. We can choose 1 out of 8 edges: top, left, bottom, right, topLeft, bottomLeft, topRight, bottomRight.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsEdge(topLeft)
).NoDefaultPosRule();

preset.FillObjects(green:2x2);
```
todo...

## IsNotEdge
Tests whether the object is not on any of the given edges of the map. We can choose from 4 edges and freely combine them: top, left, bottom, right.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsNotEdge(top, left).IsNotOverlapping(green:2x2)
).NoDefaultPosRule();

preset.FillObjects(green:2x2);
```
todo...

## IsNextTo
Tests whether any tile of the object is adjacent to one of the given objects. Diagonals aren't included.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsNextTo(blue:2x2).IsNotOverlapping(green:2x2)
);

preset.FillObjects(green:2x2);
```
todo...

## IsNotNextTo
Tests whether all tiles of the object are not adjacent to any of the given objects. Diagonals aren't included.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsNotNextTo(blue:2x2).IsNotOverlapping(green:2x2)
);

preset.FillObjects(green:2x2);
```
todo...

## IsOverlapping
Tests whether the object is overlapping one of the given objects.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsOverlapping(blue:2x2).IsNotOverlapping(green:2x2)
);

preset.FillObjects(green:2x2);
```
todo...

## IsNotOverlapping
Tests whether the object is not overlapping any of the given objects.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsNotOverlapping(green:2x2, blue:2x2)
);

preset.FillObjects(green:2x2);
```
todo...

## Example
todo...

## Full code
todo...