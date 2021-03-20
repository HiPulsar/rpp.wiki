In this tutorial you'll learn about another big r++ feature, which is objects. In this part we will see what the objects are and how to create them.

## About objects
In r++ objects are used to represent a collection of tiles. They can be for example a tree, a cactus, a lamp or a big unhook, essentially anything made out of more than 1 tile.<br/>
<br/>
Objects support pretty much everything that integers do. We can rotate them, insert them, create tests for them and so on. On the surface everything is simple and straightforward, but it's not really all that lovely. You need to keep in mind, that objects are very complex and they come with some limitations. We will need to dissect them a bit, in order to be able to use them correctly.

## Anchor
Every object in r++ contains a special tile, called anchor. An anchor is simply the top most and then left most tile of an object.
> Note: not top left!

For example here's an anchor of a 3x2 rectangle:<br/>
todo...<br/>
<br/>
And here's an anchor of a 4x4 circle:<br/>
todo...<br/>
<br/>
Let's say, that we have a 3x2 object, just like the one above. If we were to rotate it by 90° clockwise, its anchor would be located in the top right corner and by definition it wouldn't be an anchor anymore. That's why whenever we rotate an object, its anchor changes accordingly:<br/>
todo...

## Other properties
One of the properties exclusive to objects, is that they can only contain unique indices and there's a good reason for that. Without this simple property, r++ would need a much more complex mechanism to cope with objects.<br/>
This property however, creates another limitation. We cannot rotate individual indices, which means, that it's impossible to let's say, create a 2x2 object using only a single corner with 4 different rotations. We can only rotate an object as a whole.<br/>
<br/>
Another property, is that objects are stored in the exact same way, as they are in a tileset. What you see, is what you get. The relative position of the tiles doesn't change.<br/>
<br/>
For example, if you were to create a 2x2 object out of the following tiles:<br/>
todo...<br/>
<br/>
You would actually create a 3x3 object.

## Creating an object
To create an object, we follow the same principles as with integers. We specify a type, which in this case is `object` and assign some value to it. Here a value is where it gets tricky, fortunately **base.r** provides us 2 simple functions, which we can use to create a new object.<br/>
<br/>
Let's say we want to create an object, which represents a 2x2 silver tile from **generic_unhookable**. Here's how we can do it:
```cpp
object big1 = Indices(3, 4, 19, 20);
object big2 = Rect(3, 20);
```
Both of these objects will contain tiles `3`, `4`, `19`, `20`.<br/>
<br/>

todo...