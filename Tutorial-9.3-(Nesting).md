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
todo...

## Invoke
todo...

## Passing data between functions
todo...