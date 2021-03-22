In this part we will cover the remaining tests for indices, which we didn't learn about before, simply because of the lack of knowledge about objects. We will finish it off with some simple example.

## HasSpaceFor
Tests whether there is enough space to place a given object.<br/>
<br/>
Example:
```javascript
Insert(green).If(
    IndexAt([0, 0]).HasSpaceFor(:2x2)
);
```
todo...

## IsOverlapping
Tests whether the tile is overlapping any of the given objects.<br/>
<br/>
Example:
```javascript
Insert(green).If(
    IndexAt([0, 0]).IsOverlapping(yellow:1x2, blue:2x1)
);
```
todo...

## IsNotOverlapping
Tests whether the tile is not overlapping any of the given objects.<br/>
<br/>
Example:
```javascript
Insert(green).If(
    IndexAt([0, 0]).IsNotOverlapping(yellow:1x2, blue:2x1)
);
```
todo...

## Example
todo...

## Full code
todo...