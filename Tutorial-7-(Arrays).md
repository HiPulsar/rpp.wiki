In this tutorial we will take a look at arrays, how to create and use them. At the end we will simplify our unhook automapper using arrays.

## Arrays
Arrays are yet another type in r++. They let you store multiple values in a single variable. Each value has an index assigned to it, which we can later use to access them individually. We already worked with arrays indirectly through objects, since object is nothing more than a specialized array of integers, therefore most of the things covered in this tutorial will apply to objects as well.<br/>
<br/>
To create an array we declare it like any other variable. The only difference is that we add a keyword `array` in front of the type:
```javascript
array int integers; // array of ints
array float floats; // array of floats
array object objects; // array of objects
```
In case of arrays, we don't have to assign anything to them, since it's perfectly valid to have an empty collection. However most of the time we want arrays to store some values, and luckily **base.r** gives us a set of useful utility functions. Here are some examples:
```javascript
array int integers = util:ArrayInt(1, 2.V, 3.H, 3.VHR); // integers = { 1, 2.V, 3.H, 3.VHR }
array float floats = util:ArrayFloat(5.61, 3.13); // floats = { 5.61, 3.13 }
array object objects = util:ArrayObject(Indices(1, 2), Rect(1, 17)); // objects = { { 1*, 2 }.N, { 1*, 17 }.N }
```
Utilities for remaining types are named accordingly.

## Properties
Arrays have only 2 properties, which we can access using `.` operator:
* `count` - number of values
* `last` - index of the last value, same as `count - 1`

These properties are crucial for accessing values. Here's a short example demonstrating the use of both:
```javascript
int i = 0;

array int a = util:ArrayInt(1, 2, 3);
i = a.last; // i = 2
i = a.count; // i = 3

array int e;
i = e.last; // i = -1
i = e.count; // i = 0
```

## Accessing values
To access individual values, we have to use an index operator `[]` in the following way:
```javascript
array int a = util:ArrayInt(1, 2, 3);
int i = a[0]; // i = 1
```
> Note: arrays are indexed from `0`, meaning that the first value is at `[0]`.

todo...