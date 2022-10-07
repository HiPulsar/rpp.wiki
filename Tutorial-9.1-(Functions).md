In this tutorial we will take a brief look at functions. Since functions are a pretty rich feature, the tutorial is split into a few parts.

## Functions
Now that you've learned about presets, you have a rough idea of what functions are, since they are very similar. However unlike presets, functions do not create a new run every time they're called. On top of that, functions can return a value of any type, which makes them a perfect tool for encapsulating tasks. Another thing is that only functions support nesting, which we will talk about in the next part.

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
* `type` - type of the value returned by the function, `null` indicates nothing is returned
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
Calling a function is pretty much the same as calling a preset. The only difference being a lack of the `preset` keyword:
```javascript
Sum(5, 10);
```
When it comes to parameters, the same rules apply to functions.<br/>
<br/>
As we know, function can return values. This lets us use them in the exact same contexts as variables. For example we could assign the result of `Sum` to a variable:
```javascript
int sum = Sum(5, 10); // sum = 15
```