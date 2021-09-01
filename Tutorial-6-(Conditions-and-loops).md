At this point you know everything you need to create any automapper in r++. However we cannot forget, that it's an actual language. In fact, everything we used so far is written in r++. Knowing more about the language itself will allow you to write reusable code and simplify it even further.<br/>
<br/>
In this tutorial you'll learn about the basic mechanisms, which is **if statements** and **loops**.

## If statement
An if statement is simply a block of code, which is executed only when the condition results in `true`. This is especially useful when we want to generalize our code.<br/>
<br/>
First let's talk about conditions. In r++ there are 6 comparison operators:
- `==` - equal 
- `!=` - not equal
- `<` - less than
- `<=` - less than or equal
- `>` - greater than
- `>=` - greater than or equal

Each of these results in a value of type `bool`, which can be either `true` or `false`.<br/>
Here's an example:
```javascript
bool b1 = 1 == 1; // b1 = true
bool b2 = 1 != 1; // b2 = false
```

On top of that r++ has 3 logical operators:
- `and` - logical AND
- `or` - logical OR
- `not` - logical NOT

Operators `and` and `or` require values of type `bool` on each side, and operator `not` requires a single value of type `bool` on the right side. Logical AND results in `true` only when both values are `true`, logical OR results in `true` when at least one of the values is `true`, logical NOT flips the value.<br/>
Here's an example:
```javascript
bool b1 = 1 == 1 and 2 == 2; // b1 = true
bool b2 = 1 != 1 and 2 == 2; // b2 = false

bool b3 = 1 == 1 or 2 == 2; // b3 = true
bool b4 = 1 != 1 or 2 == 2; // b4 = true

bool b5 = not 1 == 1; // b5 = false
bool b6 = not 1 != 1; // b6 = true
```

## Loops
todo...