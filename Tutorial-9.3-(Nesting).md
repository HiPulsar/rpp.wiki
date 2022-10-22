## Nesting
In r++ there is a yet another type of function called a nested function. This is the mechanism that allows us to write long chains of function calls:
```javascript
Insert(1).Chance(50).NoDefaultPosRule();
```
At first glance this doesn't really seem any different than 3 separate function calls, however this way, we can prevent users from misusing our interface. For example if these functions weren't nested, we would be able to call them in the wrong order:
```javascript
Chance(50);
Insert(1);
NoDefaultPosRule();
```
And this is extremely error-prone. We would need to somehow track the order of function calls and throw an error whenever `Insert()` is not called first. And while nested functions can be called in any order, we can at least ensure, that our main function is always first and build our interface from there.<br/>
<br/>
On the other hand, nested functions greatly improve readability from the user's perspective. Since everything needs to be done in a single chain of function calls, it always ends up being in one place. But enough praising, while it's nice from this side, it's not really so nice from the other side, which is where we are going.

## Creating a nested function
There are 2 parts to a nested function. First is a normal function which specifies its nested functions:
```javascript
function->type signature nested(name1, name2, name3, ...)
    ...
    return value;
end
```
Here the only new thing is:
* `nested(...)` -> the list of nested functions belonging to this function.

Now for the second part we write:
```javascript
nested function->type name.signature
    ...
    return value;
end
```
Let's break it down:
* every nested function starts with the `nested` keyword, followed by the `function` keyword and a return type, followed by the `name` of the function declaring this nested function, followed by `signature`, and ends with the `end` keyword
* `type` - type of the value returned by the function, it must match the return type of the function declaring this nested function, `null` indicates that nothing is returned
* `name` - name of the function declaring this nested function
* `signature` - consists of functions's name and a list of parameters
* `return value;` - stops the execution of the function and returns `value`, in a non-returning function `return` is not required, but can still be used without `value`
* `...` - this is where we write our usual r++ code, it will be executed when the function is called

So aside from the `nested` keyword and the need to specify the names, there's nothing really new here.<br/>
<br/>
Let's try some simple example. We will write a function that shifts tiles by a certain amount. We'll start by creating empty functions for now:
```javascript
function->null Shift(array int indices) nested(By)
end

nested function->null Shift.By(coord offset)
end
```

todo...

## Invoke
todo...

## Passing data between functions
todo...