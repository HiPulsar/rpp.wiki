
In this tutorial we will learn more about the preset feature and create a simple preset for placing borders. We will also see, how we can use it with different tilesets.

## Presets
Presets are nothing more than reusable runs and you can think of them as templates. We can essentially create a run, where the user can inject the values of his choice. We already used one such preset `FillObjects`, which created a run based on the objects we passed to it. Internally it loops through all objects and creates a rule for each of them.<br/>
<br/>
Unlike everything we wrote up until now, presets are not executed by the program and we need to explicitly ask for that. In a way it's similar to variables, where we first introduce a name, and then this name refers to some value. The difference is that presets aren't values, they are blocks of code, therefore we need to use a slightly more sophisticated syntax.

## Signature
In r++ all functions have a signature, which is used to identify them. It's basically the full name of a function, which includes the name itself and a list of parameter types.

todo...

## Creating a preset
To create a preset we write:
```javascript
preset signature
    ...
end
```
Let's break it down:
* every preset starts with the  `preset`  keyword followed by a `signature` and ends with the  `end`  keyword
* `...`  - this is where we write our usual r++ code, it will be executed when the preset is called

## Example
todo...

## Full code
todo...