In this tutorial, you'll learn how to create a simple automapper for your tileset. Throughout all of the tutorials - with one exception, **generic_unhookable** tileset will be used, however you can use any other tileset.<br/>

## About automappers
In short an automapper is a little program, which performs some kind of manipulation, based on some conditions. Every automapper contains runs, and every run contains a set of rules.<br/>
<br/>
The way automappers work is similar to the way we read (left to right and top to bottom). Imagine however, that you're reading each letter separately and that you've been told to change every letter _a_ to _b_. This is exactly the way automappers work, but they are able to do a little bit more than that.<br/>
<br/>
Well then, enough theory, let's start coding.

## Setting up
The very first line of every automapper will look like this:
```cpp
#include "base.r"
```
This line is a directive, which tells the program to paste the content of the file **base.r** in that same line. This file is the most important part of r++, as it contains the implementation (aka code) of all of the functions that we will be using to create every automapper. Make sure that this file is in the same directory as your automapper.<br/>
<br/>
It is also possible to use a full path like this:
```cpp
#include "C:\rules++\base.r"
```
However you should avoid this, in case you'd want to share your code with somebody.<br/>
<br/>
Now we need to set the name of the output file, to the name of our tileset:
```cpp
#tileset "generic_unhookable"
```
Thanks to this directive, program will generate a file called **generic_unhookable.rules**.

## Creating an automapper
Now we will start to write our first automapper. It's going to be an automapper that clears all of the tiles from the map.<br/>
Every automapper has to follow a certain order of function calls, otherwise the compilation will result in an error. First we need to create a new automapper and give it some name. We do it by writing:
```cpp
AutoMapper("Sweeper");
```
> Note: _r++ is case sensitive: Automapper != AutoMapper._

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