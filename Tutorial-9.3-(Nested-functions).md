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
And this is extremely error-prone. We would need to somehow check the order of function calls and throw an error whenever `Insert()` is not called first. And while nested functions can be called in any order, we can at least ensure, that our main function is always called first and build our interface from there.<br/>
<br/>
On the other hand, nested functions greatly improve readability from the user's perspective. Since everything needs to be done in a single chain of function calls, it always ends up being in one place.

## Creating a nested function
There are 2 parts to a nested function. First is a normal function which specifies its nested functions:
```javascript
function->type signature nested(name1, name2, name3, ...)
    ...
    return value;
end
```
Here the only new thing is:
* `nested(...)` -> a list of nested functions belonging to this function.

Now for the second part we write:
```javascript
nested function->type name.signature
    ...
    return value;
end
```
Which is also nothing new except for:
* `nested` keyword indicating this is a nested function
* `name` - name of the function this nested function belongs to

Important thing to note here, is that returning from a nested function isn't very useful. It exists purely to enable functions such as `If`.<br/>
<br/>
Now we will build a simple interface to shift specific tiles by a given offset. First let's prepare our functions:
```javascript
function->null Shift(array int indices) nested(By)
    // ...
end

nested function->null Shift.By(coord offset)
    // ...
end
```

## Invoking nested functions
`invoke(nested)` is a mechanism exclusive to a function specifying nested functions. It gives us a way to run all of the nested functions called by the user. In our case it will look like this:
```javascript
function->null Shift(array int indices) nested(By)
    invoke(nested);
end
```
Now let's see what happens, when we call our function:
```javascript
function->null Shift(array int indices) nested(By)
    warning("Shift");
    invoke(nested);
    warning("Shift");
end

nested function->null Shift.By(coord offset)
    warning("By");
    // ...
end

Shift(1, 2).By([10, 0]);
```
todo...

## Passing data between functions
todo...