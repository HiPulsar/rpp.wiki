In this tutorial, you'll learn about the rules in more detail. This topic is a big one, which is why it's splitted into few parts. At the end of it, you'll be finally able to write some useful automappers.<br/>
<br/>
This part will cover all of the basic rules, that you can use in r++.

## Insert
`Insert` is a function that initiates a new rule. We've seen it already and it looks like this:
```cpp
Insert(1);
```
This line will produce a default rule for index `1`, which we have already covered before.<br/>
<br/>
What you might not know however, is that you can pass more than a single index and `Insert` will produce the same rule for each of them:
```cpp
Insert(1, 2, 3, 4, 5, 10, 17);
```
Even better, you can actually pass indices as `int`, `coord`, `range`, `object` or `array int`, which is another powerful feature of r++. However, because it is an advanced topic, we're not going to dive into details for now.<br/>
<br/>
Just keep in mind, that the line above can be written as:
```cpp
Insert(1_5, 10, [1, 1]);
```

## Insert's nested functions
Nesting is another feature, exclusive to r++. It is the most advanced topic, which we will cover at the very end of this series. For now all you need to know, is that the nested functions:
* can be called in any order
* are accessed using operator `.`
* do something

When you look into **base.r** file, insert function is defined as:
```cpp
function->null Insert(array int aIndices) 
  nested(
    Config,
    NoDefaultPosRule, Chance, If
  )
```
For now we will focus on the last 3 nested functions. Here's what they do:
* `NoDefaultPosRule()` prevents from using the default rule `IndexAt([0, 0]).IsFull()`.
* `Chance(float)` specifies the probability of insertion. The value of `2`, means that there's a probability of `1/2`. r++ also supports percents, so the value of `50%`, means that there's a `50%` chance.
* `If(array bool)` is just a syntax candy. This is where we put all of our pos rules (aka `IndexAt`).

We can combine these functions in any order. Following example showcases this concept:
```cpp
Insert(1).If(
  IndexAt([1, 0]).IsFull()
).Chance(2).NoDefaultPosRule();

Insert(1).Chance(50%).NoDefaultPosRule().If(
  IndexAt([1, 0]).IsFull()
);
```
Both expressions will produce the same rule.

## IndexAt
`IndexAt` is a function that initiates a new pos rule. A pos rule is simply a part of the rule, where we can test some stuff and if all of the tests pass, the automapper will insert a tile.<br/>
<br/>
Here's how this function looks like:
```cpp
IndexAt([0, 0]);
```
This line will produce a new pos rule for position `[0, 0]`.
> Note: _`IndexAt` can be called only inside of the `If` function, otherwise it won't have any effect. It is so, to ensure the proper order of calls._

Just like with `Insert`, we can pass multiple coordinates to `IndexAt`, which will produce the same pos rule for each position. However in this case, we can only use coordinates:
```cpp
IndexAt([-1, 0], [0, 0], [1, 0]).IsFull();
```
This line will produce a pos rule, which tests whether the currently automapped tile, as well as the tiles to the left and right, aren't empty.

## IndexAt's nested functions
Let's have a quick peak at the definition of `IndexAt`:
```cpp
function->bool IndexAt(array coord aCoords) 
  nested(
    Config,
    Is, IsNot, IsEmpty, IsEmptyAt, IsFull, IsFullAt, IsOut, IsNotOut,
    IsEdge, IsNotEdge,
    IsNextTo, IsNotNextTo,
    IsWall, IsOuterCorner, IsInnerCorner,
    HasSpaceFor,
    IsNotOverlapping, IsOverlapping
  )
```
Right now we are interested only in 2nd, 3rd and 4th line of the nested functions.<br/>
<br/>
When it comes to pos rule functions, we need to be a little more careful, as some of them will cancel each other. For example you can't write a code like this:
```cpp
Insert(1).If(IndexAt([0, 0]).IsEmpty().IsFull());
```
Quantum physics doesn't apply to r++. A tile cannot be empty and not empty at the same time.<br/>
<br/>
Let's have a look at all of the functions, that we're interested in and see what they do:
* `Is(array int)` tests whether a tile is one of the given indices.
* `IsNot(array int)` tests whether a tile isn't any of the given indices.
* `IsEmpty()` tests whether a tile is empty.
* `IsEmptyAt(array int)` tests whether the adjacent tiles are empty. Possible values: `top` `right` `bottom` `left` `topLeft` `topRight` `bottomRight` `bottomLeft`. _Values can be combined._
* `IsFull()` tests whether a tile isn't empty.
* `IsFullAt(array int)` tests whether the adjacent tiles aren't empty. Possible values: `top` `right` `bottom` `left` `topLeft` `topRight` `bottomRight` `bottomLeft`. _Values can be combined._
* `IsOut()` tests whether a tile is laying outside of the map boundaries.
* `IsNotOut()` tests whether a tile is laying within the map boundaries.
* `IsEdge(int)` tests whether a tile is laying on one of the edges of the map. Possible values: `top` `right` `bottom` `left` `topLeft` `topRight` `bottomRight` `bottomLeft`. _Values cannot be combined._
* `IsNotEdge(array int)` tests whether a tile is not laying on any of the given edges of the map. Possible values: `top` `right` `bottom` `left`. _Values can be combined._
* `IsNextTo(array int)` tests whether a tile is touching any of the given indices orthogonally.
* `IsNotNextTo(array int)` tests whether a tile is not touching given indices orthogonally.

It might look scary at first, but trust me, it's not. Half of these, are just a more meaningful version of another pos rule. For example these 2 lines produce the same pos rule:
```cpp
IndexAt([5, 0]).IsNotOut().IsNot(5, 17, 2, 139, 35);
IndexAt([5, 0]).IsNot(5, 17, 2, -1, 139, 35);
```
As you may probably tell, the first one is much easier to read.

## Example
In this example we will recreate a very well known automapper, which randomizes 1x1 tiles.<br/>
<br/>
Let's write down all of the indices, that we will need:
```cpp
// silver - 1, 2, 16, 17, 18, 32, 33, 34
// gold - 8, 9, 23, 24, 25, 39, 40, 41
// bronze - 129, 130, 144, 145, 146, 160, 161, 162
```
We're going to make 3 automappers, 1 for each color. All of them will do the exact same thing, only the indices will differ. Let's begin with the silver ones.<br/>
<br/>
First we create a new automapper:
```cpp
AutoMapper("Random Silver");
```
Next we store our indices in some variables:
```cpp
int silver:1 = 1;
int silver:2 = 2;
int silver:3 = 16;
int silver:4 = 17;
int silver:5 = 18;
int silver:6 = 32;
int silver:7 = 33;
int silver:8 = 34;
```
Now we need to create a run and insert a default tile before we randomize anything. This is for a reason and I will address it in a moment:
```cpp
NewRun();
Insert(silver:1);
```
And that's it, we're done with preparations. Now we need to think, how the randomizing should work.<br/>
<br/>
First things first, what do we exactly want it to do? Well, we want an equal distribution of all of the tiles, including all rotations. An equal distribution basically means an equal chance. For that, we need to know, how many tiles we are dealing with. We have `8` tiles, where each can have `8` rotations, so the chance we're looking for is `8 * 8`. This means, that every rule, will have roughly around `1.5%` chance to be applied.<br/>
<br/>
Now you may probably guess, why we are replacing every tile with a default one beforehand. It is because there is no guarantee, that any of these rules will be applied and the automapper may simply leave some of the tiles untouched. If for example there were some big tiles on the map, it would result in some nasty bugs.<br/>
<br/>
Ok enough talking, let's implement our idea. First we declare a chance:
```cpp
int silver:chance = 8 * 8;
```
Now we'll create a ruleset for our first tile. It will look like this:
```cpp
Insert(
  silver:1, silver:1.V, silver:1.H, silver:1.R, silver:1.VH, silver:1.VR, silver:1.HR, silver:1.VHR
).Chance(silver:chance);
```
All that's left, is to replicate this line for each tile:
```cpp
Insert(
  silver:2, silver:2.V, silver:2.H, silver:2.R, silver:2.VH, silver:2.VR, silver:2.HR, silver:2.VHR
).Chance(silver:chance);
Insert(
  silver:3, silver:3.V, silver:3.H, silver:3.R, silver:3.VH, silver:3.VR, silver:3.HR, silver:3.VHR
).Chance(silver:chance);
Insert(
  silver:4, silver:4.V, silver:4.H, silver:4.R, silver:4.VH, silver:4.VR, silver:4.HR, silver:4.VHR
).Chance(silver:chance);
Insert(
  silver:5, silver:5.V, silver:5.H, silver:5.R, silver:5.VH, silver:5.VR, silver:5.HR, silver:5.VHR
).Chance(silver:chance);
Insert(
  silver:6, silver:6.V, silver:6.H, silver:6.R, silver:6.VH, silver:6.VR, silver:6.HR, silver:6.VHR
).Chance(silver:chance);
Insert(
  silver:7, silver:7.V, silver:7.H, silver:7.R, silver:7.VH, silver:7.VR, silver:7.HR, silver:7.VHR
).Chance(silver:chance);
Insert(
  silver:8, silver:8.V, silver:8.H, silver:8.R, silver:8.VH, silver:8.VR, silver:8.HR, silver:8.VHR
).Chance(silver:chance);
```
And our automapper for silver unhooks is ready. For other colors we have to copy this code and change variables/indices.<br/>
<br/>
This code isn't the best way to approach this kind of automapper and you'll see why in the next tutorial, which is about the `Config` function. However, we were able to use our current knowledge, to create something useful.

## Full code
```cpp
#include "base.r"
#tileset "generic_unhookable"

AutoMapper("Random Silver");

int silver:1 = 1;
int silver:2 = 2;
int silver:3 = 16;
int silver:4 = 17;
int silver:5 = 18;
int silver:6 = 32;
int silver:7 = 33;
int silver:8 = 34;

NewRun();
Insert(silver:1);

int silver:chance = 8 * 8;
Insert(
  silver:1, silver:1.V, silver:1.H, silver:1.R, silver:1.VH, silver:1.VR, silver:1.HR, silver:1.VHR
).Chance(silver:chance);
Insert(
  silver:2, silver:2.V, silver:2.H, silver:2.R, silver:2.VH, silver:2.VR, silver:2.HR, silver:2.VHR
).Chance(silver:chance);
Insert(
  silver:3, silver:3.V, silver:3.H, silver:3.R, silver:3.VH, silver:3.VR, silver:3.HR, silver:3.VHR
).Chance(silver:chance);
Insert(
  silver:4, silver:4.V, silver:4.H, silver:4.R, silver:4.VH, silver:4.VR, silver:4.HR, silver:4.VHR
).Chance(silver:chance);
Insert(
  silver:5, silver:5.V, silver:5.H, silver:5.R, silver:5.VH, silver:5.VR, silver:5.HR, silver:5.VHR
).Chance(silver:chance);
Insert(
  silver:6, silver:6.V, silver:6.H, silver:6.R, silver:6.VH, silver:6.VR, silver:6.HR, silver:6.VHR
).Chance(silver:chance);
Insert(
  silver:7, silver:7.V, silver:7.H, silver:7.R, silver:7.VH, silver:7.VR, silver:7.HR, silver:7.VHR
).Chance(silver:chance);
Insert(
  silver:8, silver:8.V, silver:8.H, silver:8.R, silver:8.VH, silver:8.VR, silver:8.HR, silver:8.VHR
).Chance(silver:chance);



AutoMapper("Random Gold");

int gold:1 = 8;
int gold:2 = 9;
int gold:3 = 23;
int gold:4 = 24;
int gold:5 = 25;
int gold:6 = 39;
int gold:7 = 40;
int gold:8 = 41;

NewRun();
Insert(gold:1);

int gold:chance = 8 * 8;
Insert(
  gold:1, gold:1.V, gold:1.H, gold:1.R, gold:1.VH, gold:1.VR, gold:1.HR, gold:1.VHR
).Chance(gold:chance);
Insert(
  gold:2, gold:2.V, gold:2.H, gold:2.R, gold:2.VH, gold:2.VR, gold:2.HR, gold:2.VHR
).Chance(gold:chance);
Insert(
  gold:3, gold:3.V, gold:3.H, gold:3.R, gold:3.VH, gold:3.VR, gold:3.HR, gold:3.VHR
).Chance(gold:chance);
Insert(
  gold:4, gold:4.V, gold:4.H, gold:4.R, gold:4.VH, gold:4.VR, gold:4.HR, gold:4.VHR
).Chance(gold:chance);
Insert(
  gold:5, gold:5.V, gold:5.H, gold:5.R, gold:5.VH, gold:5.VR, gold:5.HR, gold:5.VHR
).Chance(gold:chance);
Insert(
  gold:6, gold:6.V, gold:6.H, gold:6.R, gold:6.VH, gold:6.VR, gold:6.HR, gold:6.VHR
).Chance(gold:chance);
Insert(
  gold:7, gold:7.V, gold:7.H, gold:7.R, gold:7.VH, gold:7.VR, gold:7.HR, gold:7.VHR
).Chance(gold:chance);
Insert(
  gold:8, gold:8.V, gold:8.H, gold:8.R, gold:8.VH, gold:8.VR, gold:8.HR, gold:8.VHR
).Chance(gold:chance);



AutoMapper("Random Bronze");

int bronze:1 = 129;
int bronze:2 = 130;
int bronze:3 = 144;
int bronze:4 = 145;
int bronze:5 = 146;
int bronze:6 = 160;
int bronze:7 = 161;
int bronze:8 = 162;

NewRun();
Insert(bronze:1);

int bronze:chance = 8 * 8;
Insert(
  bronze:1, bronze:1.V, bronze:1.H, bronze:1.R, bronze:1.VH, bronze:1.VR, bronze:1.HR, bronze:1.VHR
).Chance(bronze:chance);
Insert(
  bronze:2, bronze:2.V, bronze:2.H, bronze:2.R, bronze:2.VH, bronze:2.VR, bronze:2.HR, bronze:2.VHR
).Chance(bronze:chance);
Insert(
  bronze:3, bronze:3.V, bronze:3.H, bronze:3.R, bronze:3.VH, bronze:3.VR, bronze:3.HR, bronze:3.VHR
).Chance(bronze:chance);
Insert(
  bronze:4, bronze:4.V, bronze:4.H, bronze:4.R, bronze:4.VH, bronze:4.VR, bronze:4.HR, bronze:4.VHR
).Chance(bronze:chance);
Insert(
  bronze:5, bronze:5.V, bronze:5.H, bronze:5.R, bronze:5.VH, bronze:5.VR, bronze:5.HR, bronze:5.VHR
).Chance(bronze:chance);
Insert(
  bronze:6, bronze:6.V, bronze:6.H, bronze:6.R, bronze:6.VH, bronze:6.VR, bronze:6.HR, bronze:6.VHR
).Chance(bronze:chance);
Insert(
  bronze:7, bronze:7.V, bronze:7.H, bronze:7.R, bronze:7.VH, bronze:7.VR, bronze:7.HR, bronze:7.VHR
).Chance(bronze:chance);
Insert(
  bronze:8, bronze:8.V, bronze:8.H, bronze:8.R, bronze:8.VH, bronze:8.VR, bronze:8.HR, bronze:8.VHR
).Chance(bronze:chance);
```