In this part you'll learn about another switch in r++. We'll also see how it affects the automapper.

## Overriding layer
This is the last switch, that we haven't talked about yet. It looks like this:
```cpp
OverrideLayer();
```
This switch is used for runs, therefore if we want to use it, we need to do so after creating a new run:
```cpp
NewRun();
OverrideLayer();
```
Ok so, what does it do? In short, it tells the automapper to modify the original layer. Normally, every automapper creates a copy of the layer before each run. Tests are running on the original layer, but the copy is modified. After the run, original layer is replaced with the automapped copy.<br/>
<br/>
I don't expect you to understand this, but worry not, we'll now look at some examples, to see how the automapper behaves with and without overriding switch.

## Override vs copy
In the last example, I briefly mentioned, that we have to use overriding for randomization. Why is that? This is due to how automappers work. There is nothing, that would let us choose one rule randomly. Thanks to overriding and a bunch of properly set probabilities, we are able to simulate this. We could easily observe this with `Roll()`. There is just one issue with it. Using `Roll()` will automatically enable overriding, as it is necessary for it to work, so we wouldn't see any difference. Let's imagine however, that we can disable it. Here's how it would behave without and with overriding:
```cpp
Insert(red, green, blue).If(
   IndexAt([0, 0]).Is(yellow)
).Roll();
```
![](https://github.com/Aerll/rpp/blob/master/wiki/43_rolloverride.gif?raw=true) ![](https://github.com/Aerll/rpp/blob/master/wiki/43_rollnooverride.gif?raw=true)<br/>
As you can see, something weird happened to the version without overriding, it's all blue. That's not a result we would expect. First let's have a look at what this rule really does. `Roll()` will generate the following rules:
```cpp
Insert(red).If(IndexAt([0, 0]).Is(yellow)).Chance(33.3333);
Insert(green).If(IndexAt([0, 0]).Is(yellow)).Chance(50);
Insert(blue).If(IndexAt([0, 0]).Is(yellow)).Chance(100);
```
Can you see it now? The very last rule for `blue`, has a `100%` chance. When we run this automapper without overriding, it will simply not know, whether something has changed, until the end of the run. Even if the automapper places `red`, it won't change the original layer and it will still appear as `yellow`. No matter what we do here, we will always end up with a blue map.<br/>
<br/>
By using overriding, we give the automapper access to this sacred knowledge. In this case, if it places `red`, the layer it's automapping will be modified. Now the tile will appear as `red` and the other 2 rules will always fail. In other words, with overriding enabled, the automapper knows, what the preceding rules did to the map.
> Note: this is currently the only way to achieve true randomness. You should always be using `OverrideLayer()` whenever you randomize tiles.

## When copy is better
Sometimes it is the case, that overriding is giving us wrong results. One such issue occurs, when we're building borders, but we test only a specific tile.<br/>
<br/>
Imagine we have a layer, where some tiles are already placed and we don't want the automapper to touch them. For this, we could use a mask, which can be any of the unused tiles.<br/>
<br/>
Let's see what happens, when we try to create a wall, but we change the default behavior of `IsWall()`. Instead of testing full tiles, we want it to test only our mask. We can do this by using `TestIndices()`, which we will talk about shortly:
```cpp
Insert(green).If(
    IndexAt([0, 0]).IsWall(top)
).TestIndices(red);
```
todo...<br/>
This time overriding resulted in some weird green vertical stripes, meanwhile copy does exactly what we expected. This is for the same reason as before. With overriding, automapper knows about every change, that takes place. The red shape keeps changing and our rule becomes valid for other tiles. Without overriding, the red shape won't change for the whole duration of the run.

## Testing specific tiles
Some of the tests in r++ work on full and empty tiles by default and there are times, when we need to change this behavior. That's where `TestIndices()` comes in. By using it, we send a request to our test, to use the tiles we want, instead of default full and empty. Keep in mind, that not many tests have this option available. From what we know so far, only `IsWall()`, `IsOuterCorner()` and `IsInnerCorner()` support it.<br/>
<br/>
Here's an example of how we can use it:
```cpp
Insert(1).If(
    IndexAt([0, 0]).IsWall(top)
).TestIndices(10, 255.V);
// same as
Insert(1).If(
    IndexAt([0, -1]).IsNot(10, 255.V),
    IndexAt([1, 0], [0, 1], [-1, 0], [-1, 1], [1, 1]).Is(10, 255.V)
);
```
This will tell the program to generate rules for `10` and `255.V`.<br/>
<br/>
With `TestIndices()` we can also swap full and empty by writing:
```cpp
Insert(1).If(
    IndexAt([0, 0]).IsWall(top)
).TestIndices(0);
// same as
Insert(1).If(
    IndexAt([0, -1]).IsFull(),
    IndexAt([0, 0], [1, 0], [0, 1], [-1, 0], [-1, 1], [1, 1]).IsEmpty()
);
```