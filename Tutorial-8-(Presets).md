
In this tutorial we will learn more about the preset feature and create a simple preset for placing borders. We will also see, how we can use it with different tilesets.

## Presets
Presets are nothing more than reusable runs and you can think of them as templates. We can essentially create a run, where the user can inject the values of his choice. We already used one such preset `FillObjects`, which created a run based on the objects we passed to it. Internally it loops through all of them and creates a rule for each.<br/>
<br/>
Unlike everything we wrote up until now, presets are not executed by the program and we need to explicitly ask for that by calling it. In a way it's similar to variables, where we first introduce a name, and then this name refers to some value. The difference is that presets aren't values, they are blocks of code, therefore we need to use a slightly more sophisticated syntax.

## Signature
In r++ all functions have a signature, which is used to identify them. It's basically the full name of a function, which includes the name itself and a list of parameter types. Here are some examples:
```javascript
Function(int i)
Function(coord c)
Function(int x, int y)
Function(int x, int y, int z)
AnotherFunction()
YetAnotherOne(range r, coord c)
```
As you may have noticed, there are 4 signatures with the same name, yet they would be perfectly valid to use. If we write down the full name for each of these, we get the following:
```javascript
name: Function -> types: int
name: Function -> types: coord
name: Function -> types: int int
name: Function -> types: int int int
```
We can see that the types are different, therefore all signatures are different.<br/>
<br/>
But it doesn't end there, signature is also unique to the kind of function we're using. We can use the same signature for a preset, function and a nested function. Here's a minimal example (which you don't have to understand at this point) showcasing this:
```javascript
#include "base.r"

AutoMapper("");

preset test()
    warning("preset.test()");
end
function->null test() nested(test)
    warning("test()");
end
nested function->null test.test()
    warning("test.test()");
end

preset.test();
test().test();
```
Even though all 3 functions have the same signature `test()`, the program has no problem distinguishing them and displays 3 warnings `preset.test()`, `test()` and `test.test()`.

## Creating a preset
To create a preset we write:
```javascript
preset signature
    ...
end
```
Let's break it down:
* every preset starts with the  `preset`  keyword followed by a `signature` and ends with the  `end`  keyword
* `signature` - consists of the preset's name and a list of parameters
* `...` - this is where we write our usual r++ code, it will be executed when the preset is called

Let's try a simple example, in which we're gonna take our very first automapper from tutorial 1 and wrap it in a preset:
```javascript
preset Sweep()
    Insert(0);
end
```
Now when we call it, it will generate a clearing run for us.<br/>
<br/>
We could make it a little better and allow the user of our preset to choose which tile to clear. In that case our preset can take an `int` and clear only tiles with the given index:
```javascript
preset Sweep(int tile)
    Replace(tile, 0);
end
```
When we call this preset, we are free to pass any number to it and it will be assigned to `tile`. This also can cause problems. What if the user passes some invalid number like `-1`. We can prevent this and validate the input. Let's throw an error when `tile` is not in range `1` to `255`:
```javascript
preset Sweep(int tile)
    if (not (tile >= 1 and tile <= 255))
        error("'tile' is out of range.");
    end
    Replace(tile, 0);
end
```

## Calling a preset
We already know how to call a preset, since we used `FillObjects` on several occasions, but as a remainder, here's how we would call both versions of the above `Sweep` preset:
```javascript
preset.Sweep(); // calls 'preset Sweep()'
preset.Sweep(1.N); // calls 'preset Sweep(int tile)'
```
todo...

## Example
todo...

## Full code
todo...