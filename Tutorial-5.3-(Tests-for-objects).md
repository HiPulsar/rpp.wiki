In this tutorial we will go through all of the tests for objects. At the end, we will try to write a pretty complex automapper, which makes use of some of the tests.

## Object
You can think of this function as a replacement for `IndexAt`. Unlike `IndexAt` however, this function doesn't take any coordinates. This is simply because it wouldn't make any sense. We will be using it to write tests for objects in the exact same way as we did until now.<br/>
<br/>
Example:
```javascript
InsertObject(:2x2, :2x2.R).If(
    Object().HasSpace()
);
```
Here `Object` refers to each object we're inserting. In our case it's `:2x2` and `:2x2.R`.

## HasSpace
Tests whether there is enough space to place the object.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x1).If(
    Object().HasSpace().IsNotOverlapping(green:2x1)
);

preset.FillObjects(green:2x1);
```
todo...

## Fits
Tests whether the object fits perfectly into a shape.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x1).If(
    Object().Fits()
);

preset.FillObjects(green:2x1);
```
todo...

## IsOver
Tests whether the object is over any of the given objects. This function tests only anchors.<br/>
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
Tests whether the object is on the edge of the map. We can choose 1 out of 8 edges: `top`, `left`, `bottom`, `right`, `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsEdge(bottomRight)
).NoDefaultPosRule();

preset.FillObjects(green:2x2);
```
todo...

## IsNotEdge
Tests whether the object is not on any of the given edges of the map. We can choose from 4 edges and freely combine them: `top`, `left`, `bottom`, `right`.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x2).If(
    Object().IsNotEdge(bottom, right).IsNotOverlapping(green:2x2)
).NoDefaultPosRule();

preset.FillObjects(green:2x2);
```
todo...

## IsNextTo
Tests whether any tile of the object is adjacent to any tile of one of the given objects. Diagonals aren't included.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x1).If(
    Object().IsNextTo(blue:1x2).IsNotOverlapping(green:2x1)
);

preset.FillObjects(green:2x1);
```
todo...

## IsNotNextTo
Tests whether all tiles of the object are not adjacent to any tile of any of the given objects. Diagonals aren't included.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x1).If(
    Object().IsNotNextTo(blue:1x2).IsNotOverlapping(green:2x1)
);

preset.FillObjects(green:2x1);
```
todo...

## IsOverlapping
Tests whether the object is overlapping one of the given objects.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x1).If(
    Object().IsOverlapping(blue:1x2).IsNotOverlapping(green:2x1)
);

preset.FillObjects(green:2x1);
```
todo...

## IsNotOverlapping
Tests whether the object is not overlapping any of the given objects.<br/>
<br/>
Example:
```javascript
InsertObject(green:2x1).If(
    Object().IsNotOverlapping(green:2x1, blue:1x2)
);

preset.FillObjects(green:2x1);
```
todo...

## Example
todo...

## Full code
todo...