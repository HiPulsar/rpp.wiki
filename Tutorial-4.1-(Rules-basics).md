In this tutorial, you'll learn about the rules in r++. Since it is a big topic, it is split into few parts. This part is an introduction.

## About rules
Rules allow us to give the automapper a list of requirements, that the tile needs to meet, in order to be placed. Simply put, it's nothing more than a test. If the test passes, the tile is placed. If not, automapper moves on to the next rule.<br/>
<br/>
Automappers execute all of the rules in the same order they're written. There's no such thing such as skipping a rule or choosing one rule out of many. Everything will be executed, for every tile on the map, no matter what.<br/>
<br/>
It's a really simple method and does the job, but unfortunately it has a big drawback, it may lead to many problems and unexpected results. In r++, these are easier to deal with and some are even solved for you, but you can still fall for some traps. We will look at some examples in another part.

## Insert
Insert is the body of a rule in r++. This is where we can tell the automapper what to place and when.<br/>
<br/>
The structure of every rule is as follows:
* index to insert
* list of tests

And optionally:
* chance
* no default test

Let's have a look at how it looks in practice:
```cpp
Insert(1).If(IndexAt([-1, 0]).Is(5)).Chance(50).NoDefaultPosRule();
```
