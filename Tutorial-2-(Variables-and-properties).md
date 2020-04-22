In this tutorial, you'll learn about variables, how to use them and what are the properties in r++. We will also use this to create another simple automapper.

## Variables
You can think of a variable as of an alias/name for the values of certain type. We can change the value that it stores, but we can't change its type.<br/>
<br/>
Variables are created via declaration.

## Declaration
Declaration is a language construct, which allows us to introduce a new identifier (aka name), which we can then later use.<br/>
<br/>
One of the restrictions in r++, is that you need to assign some value to the variable, unless it's an object or an array. It is so to prevent some unintentional errors.<br/>
<br/>
Syntax of the declaration looks as following:
```cpp
_opt_<array> <type> [identifier] = [value]; // _opt_ = optional
```
Identifier can contain: **letters [a-z] [A-Z]**, **digits [0-9]** and **a colon ':'**. _Keep in mind, that the name cannot start with a number and it cannot be a keyword._ Here are some examples of valid names:
* `example1`
* `Example2`
* `EXAMPLE:3`
* `:2x2`

In r++ there are 7 data types:
* `bool` - either true or false
* `int` - an integer number
* `float` - a floating point number
* `coord` - x and y coordinates
* `range` - a range
* `string` - a sequence of characters
* `object` - a collection of indices used to represent doodads/big tiles

On top of that, each of these types can be used as an array.<br/>
<br/>
For now let's focus on 6 of them. The following code is showing how to declare each:
```cpp
bool exBool = true;
int exInt = 10;
float exFloat = 0.5;
coord exCoord = [0, 1]; // x = 0, y = 1
range exRange = 0_5; // 0, 1, 2, 3, 4, 5
string exString = "example";
```
> Note: _keep in mind that the identifiers must be unique within their scope. More on scopes in another tutorial._

After we declare a variable, we can later refer to it using identifiers.

## Identifiers
The name of the variable is also an identifier. Such identifier is linked to the variable, allowing you to access or change its value. Let's have a look at the following code:
```cpp
int x = 5;
x = 0;
int y = x + 5;
```
* In the 1st line, we declare an integer `x` and assign `5` to it.<br/>
* In the 2nd line, we assign a value of `0` to `x`. Notice how we don't write the type anymore. That's because we are using an identifier, which knows that `x` is an `int`, and that its value is `5`. After assignment `x` becomes `0`.
* In the 3rd line, we declare another integer `y` and assign a sum of `x` and `5`. This time, we access/read the value of `x`, which is `0`. Thus `y = 0 + 5`.

## Properties
The last thing, that we're gonna talk about in this tutorial are properties. Properties are nothing more, than a way to access some additional data. You can access them by using **operator '.'**.<br/>
<br/>
In r++, only some of the data types have properties. Most of them: `count`, `last`, `anchor`, `rotate` are read only. Remaining ones: `x`, `y` can be written to as well. For a complete list check the article on data types.<br/>
<br/>
Let's have a look at the following code:
```cpp
coord exCoord = [0, 0];
exCoord.x = 5;
exCoord.y = 10;
int sum = exCoord.x + exCoord.y;
```
As you probably can guess, `sum` will have a value of `15`. What happens here, is that we're changing the values of individual coordinates, by accessing them via properties of a `coord` type. The last line will be evaluated to `int sum = 5 + 10;`.

## Example
Now let's try to write some simple automapper, to get an idea why variables are so important. Let's say, that our automapper is supposed to replace gold 1x1 unhooks, with one of the silver ones. The easiest way to replace one tile with another, is to use a `Replace` function, which looks like this:
```cpp
Replace(8, 1);
```
This line will create a rule, which replaces all tiles `8` with `1`.<br/>
<br/>
For our automapper we will need 8 of these:
```cpp
Replace(8, 1);
Replace(9, 1);
Replace(23, 1);
Replace(24, 1);
Replace(25, 1);
Replace(39, 1);
Replace(40, 1);
Replace(41, 1);
```
This ruleset will replace all of the gold 1x1 unhooks, with one of the silver ones, which is exactly what we wanted.<br/>
<br/>
However, what if we changed our mind? Let's say that now we want it to replace gold 1x1 unhooks with one of the bronze ones. Normally we would need to manually change all `1`'s to `129`, which is of course completely doable in this case and I'm aware of this. However, imagine if this automapper was super complex, with hundreds of `1`'s all over the place. Not so easy anymore, right?<br/>
<br/>
To avoid such situations, we can declare a variable, which will store our destination index:
```cpp
int dest = 1;
```
And update our ruleset:
```cpp
Replace(8, dest);
Replace(9, dest);
Replace(23, dest);
Replace(24, dest);
Replace(25, dest);
Replace(39, dest);
Replace(40, dest);
Replace(41, dest);
```
Now if we want to change a silver unhook to a bronze one, we just change the value of `dest`:
```cpp
int dest = 129;
```

## Full code
```cpp
#include "base.r"
#tileset "generic_unhookable"

AutoMapper("Gold digger");
NewRun();

int dest = 129;
Replace(8, dest);
Replace(9, dest);
Replace(23, dest);
Replace(24, dest);
Replace(25, dest);
Replace(39, dest);
Replace(40, dest);
Replace(41, dest);
```