In this tutorial we will take on another big topic, which is basically the most powerful feature of r++. You'll learn how do objects work, how to create them and how to use them.

## About objects
Objects in r++, are nothing more than a collection of indices. However unlike any other collection (e.g. an array), objects have some additional properties, which make them special in a way. We use objects to describe doodads and big tiles.<br/>
<br/>
It is important to know, that objects are somewhat limited and we can only use them in a specific way.

## How do objects work?
Every object calculates a special tile, called `anchor`, which we can access via operator `.` followed by `anchor` keyword. 
_Anchor is always defined as **a top most and a left most** tile of an object._

> _Note: not top left!_

<br/>
Here's an anchor of a 3x2 object:

![](https://github.com/Aerll/rpp/blob/master/wiki/anchor_3x2.png)

Normally, if we were to rotate this object by 90* clockwise, its anchor would be located in the top right corner and by definition it wouldn't be an anchor anymore. That's why whenever we rotate an object, its anchor is recalculated: 

![](https://github.com/Aerll/rpp/blob/master/wiki/anchor_2x3.png)

Another important thing you need to know, is that objects can contain only unique indices, they cannot be rotated individually and they are sorted in an ascending order. It means, that you cannot create 2x2 object, using just a single tile with 4 different rotations.<br/>
<br/>
On top of that, keep in mind, that objects are stored in the exact same way, as they are in a tileset. The position doesn't change!<br/>
For example, if you were to create a 2x2 object out of the following tiles:

![](https://github.com/Aerll/rpp/blob/master/wiki/2x2_tile_3x3_object.png)

You would actually create a 3x3 object with an empty '+'.<br/>
<br/>
### Summary
* anchor is a top most and a left most tile of every object.
* indices must be unique, they cannot be rotated individually and they are sorted in an ascending order.
* objects are stored in the exact same way, as they are in a tileset.

## Creating objects
Now that we're done with theory, we can move on to coding. To create an object, we simply declare it, just like we do it with an index:
```cpp
object example;
```
This line will create an empty object, which is in fact not very useful. We need to add indices to it. To do that, we can use one of the functions provided in *base.r*:
* `Indices(array int)` creates an object from given indices.
* `Rect(int, int)` creates an object from all of the indices, located in given rectangle. First value represents top left corner of the rectangle. Second value represents bottom right corner of the rectangle.

Here are some examples of declaring a 2x2 object, which represents 2x2 tile from _generic_unhookable_:
```cpp
object example1 = Indices(3, 4, 19, 20);
object example2 = Rect(3, 20);
object example3 = Rect([3, 0], [4, 1]);
```
All of these objects are the same.

## Using objects




todo...