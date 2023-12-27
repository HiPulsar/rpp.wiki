## Functions
Functions are nothing more than reusable blocks of code. We can essentially wrap any logic in a function and run it from elsewhere. It's a useful tool, which makes code less repetitive and much easier to read.<br/>
<br/>
Unlike everything we wrote up until now, functions are not executed by the program and instead we need to call them. In a way it's similar to variables, where we first introduce a name, and then this name refers to some value. The difference is that functions aren't values, therefore we need to use a slightly more sophisticated syntax.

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
But it doesn't end there, signature is also unique to the kind of function we're using. We can use the same signature for a function and a nested function. Here's a minimal example (which you don't have to understand) showcasing it:
```javascript
#include "base.r"

AutoMapper("");

function->null test() nested(test)
    warning("test()");
    invoke(nested);
end
nested function->null test.test()
    warning("test.test()");
end

test().test();
```
Even though both functions have the same signature `test()`, the program has no problem with distinguishing them and displays 2 warnings `test()` and `test.test()`.

## Creating a function
To create a function we write:
```javascript
function->type signature
    ...
    return value;
end
```
Let's break it down:
* every function starts with the `function` keyword and a return type, followed by `signature`, and ends with the `end` keyword
* `type` - type of the value returned by the function, `null` indicates that nothing is returned
* `signature` - consists of functions's name and a list of parameters
* `return value;` - stops the execution of the function and returns `value`, in a non-returning function `return` is not required, but can still be used without `value`
* `...` - this is where we write our usual r++ code, it will be executed when the function is called

## Return
So what's this `return` all about? It is simply a way to pass a value back to where the function was called. In other words, a function call becomes that value. Here's a simple example of a function returning a sum of 2 values:
```javascript
function->int Sum(int a, int b)
    return a + b;
end
```
Now when we call this function with values `5` and `10`, it will give us the result of `5 + 10`.

But wait there's more, if we combine it with `if`, we can return different results. We could for example create a simple calculator:
```javascript
function->int Calculate(int a, int b, int op)
    if (op == 1)
        return a + b;
    end
    if (op == 2)
        return a - b;
    end
    if (op == 3)
        return a * b;
    end
    if (op == 4)
        return a / b;
    end

    error("Invalid operation");
end
```
When we call this function, we can specify the `op` and the function will return the result of that operation.
> Note: _Execution of all functions (except for `function->null`) must always end with a `return`. If there's a possibility for the function to not return anything, and it's not a `function->null`, you will get an error. In the function above, it is valid to omit the `return` at the end, since `error()` will immediately stop the execution._

Another important thing to note is that we can actually return from a non-returning function:
```javascript
function->null DoSomething(int tile)
    if (tile == 0)
        return;
    end
    Replace(tile, 0);
end
```

## Calling a function
Calling a function is pretty simple and we already did it several times. To call a function `Sum` from above we write the following:
```javascript
Sum(5, 10);
```
Since `Sum` returns a value, we can use it in the exact same contexts as variables. For example we could assign the result of `Sum` to a variable:
```javascript
int sum = Sum(5, 10); // sum = 15
```

## Overloads
todo...