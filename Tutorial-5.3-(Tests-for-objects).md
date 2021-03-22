In this tutorial we will go through all of the tests for objects. At the end, we will try to write a pretty complex automapper, which makes use of some of the tests.

## Object
You can think of this function as a replacement for `IndexAt`. We will be using it to write tests for objects in the exact same way as we did up until now. Unlike `IndexAt` however, this function doesn't take any coordinates. This is because it simply wouldn't make any sense.<br/>
<br/>
Here's how to use it:
```javascript
InsertObject(red:2x2).If(
    Object().HasSpace()
);
```
Here `Object` refers to each object we're inserting. In our case it's `red:2x2`.

## HasSpace
todo...

## Fits
todo...

## IsOver
todo...

## IsEdge
todo...

## IsNotEdge
todo...

## IsNextTo
todo...

## IsNotNextTo
todo...

## IsOverlapping
todo...

## IsNotOverlapping
todo...

## Example
todo...

## Full code
todo...