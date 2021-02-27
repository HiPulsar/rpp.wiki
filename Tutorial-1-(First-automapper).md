In this tutorial, you'll learn the fundamentals of r++, by creating a basic automapper for **generic_unhookable**.<br/>

## About automappers
The way automappers work is similar to the way we read (left to right and top to bottom). Imagine however, that you're reading each letter separately and that you've been told to change every letter `a` to `b`. This is essentially what automappers do.<br/>
<br/>
r++ allows us to tell the automapper what to change, and when. Let's write one.

## Setting up
The very first line of every automapper will look like this:
```cpp
#include "base.r"
```
Why is it so important? Well, **base.r** is nothing more than a huge wall of code, which defines a whole bunch of useful instructions for the automapper. To be able to use them, first we need to import them and `#include` does exactly that. It grabs the file we specified inside the quotes `""` and pastes its content in that line.
> Note: _r++ uses paths relative to the directory, from which you're running the program._

Next we will set the name of the generated file:
```cpp
#tileset "generic_unhookable"
```
This line tells the program to generate a file called **generic_unhookable.rules**. By default it uses the directory, from which you're running the program.<br/>
We can also set this path using:
```cpp
#path "C:\Secret Folder"
```

## Creating an automapper
Now we will start to write our first automapper. It's going to be an automapper that clears all of the tiles from the map.<br/>
Every automapper has to follow a certain order of function calls, otherwise the program will throw an error. First we need to create a new automapper and give it some name. We do it by writing:
```cpp
AutoMapper("Sweeper");
```
> Note: _r++ is case sensitive: Automapper is not the same as AutoMapper._

It's worth noting, that every line of code in r++ has to end with `;`. There are some exceptions to that (e.g. directives), but we will cover them in another tutorial.

## Creating a run
Next thing that we need, is a run. A run requires an automapper to be created beforehand, otherwise the compilation will result in an error. To create a single run we write:
```cpp
NewRun();
```
Additionally r++ comes with another feature, which allows you to create multiple copies of the run: 
```cpp
NewRun(3); // 3 copies
```

## Creating a rule
A ruleset requires a run to be created beforehand, otherwise the compilation will result in an error.<br/>
<br/>
As we said ealier, our automapper is supposed to clear all of the tiles from the map. The rule needs to check, whether the current tile (i.e. at position `[0, 0]`) isn't empty, and replace it with an empty tile.<br/>
In r++ such rule looks like this:
```cpp
Insert(0).If(IndexAt([0, 0]).IsFull());
```
Cool thing about r++, is that you can read the code and easily understand what it does. For now we won't dive into details on what each of these functions does, as it's unnecessary at this point, but let's talk about what each of the numbers represents.<br/>
* `Insert(0)` **0** represents an index of a tile. It's the same index that can be viewed inside the map editor. Index 0 stands for an empty tile.<br/>
* `IndexAt([0, 0])` **[0, 0]** are the coordinates, respectively x and y. In this case coordinates represent a position relative to the automapped tile. We will cover coordinates in more detail in another tutorial.

One thing worth noting, is that `IndexAt([0, 0]).IsFull()` is a default rule, so we could omit it and simply write:
```cpp
Insert(0);
```

## Compiling
To compile this code, simply drag and drop your file onto **rules++.exe**.

## Full code
```cpp
#include "base.r"
#tileset "generic_unhookable"

AutoMapper("Sweeper");
NewRun();
Insert(0).If(IndexAt([0, 0]).IsFull());
```