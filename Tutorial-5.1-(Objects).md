In this tutorial you'll learn about another big r++ feature, which is objects. In this part we will see what the objects are and how to create them.

## About objects
In r++ objects are used to represent multiple tiles as a whole. They can be a tree, cactus, lamp, big unhook... essentially anything made out of more than 1 tile. We can use objects in a very similar way to tiles.

## Creating an object
To create an object we follow the same principles as for integers. We specify a type, which in this case is `object` and assign some value to it. Here a value is where it gets tricky. Fortunately **base.r** provides 2 simple functions, which we can use to generate an object. Here are both ways to generate the same object:
```cpp
object big1 = Indices(1, 2, 17, 18);
object big2 = Rect(1, 18);
```
Both of these objects will contain tiles `1`, `2`, `17`, `18`.<br/>
<br/>

todo...

## Anchor tile
todo...