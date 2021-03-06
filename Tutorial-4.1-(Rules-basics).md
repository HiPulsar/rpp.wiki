In this tutorial, you'll learn about the rules in r++. Since it is a big topic, it is split into a few parts.

## About rules
Rules allow us to give the automapper a list of requirements, that the tile needs to meet, in order to be placed. Simply put, it's nothing more than a test. If the test passes, the tile is placed. If not, automapper moves on to the next rule.<br/>
<br/>
Automappers execute all of the rules in the same order they're written. There's no such thing, such as skipping a rule or choosing one rule out of many. Everything will be executed for every tile on the map, no matter what.<br/>
<br/>
It's a really simple method, which does the job, but unfortunately it comes with a big drawback, it may lead to many problems and unexpected results. In r++, these are easier to deal with and some are even solved for you, but you can still fall for some traps. We will look at some examples in another part.

## Insert
Insert is the body of a rule in r++. This is where we can tell the automapper what to place and when.<br/>
<br/>
The structure of every rule is as follows:
* index to insert
* list of tests

And optionally:
* chance
* no default test

Let's start with the simplest rule we can make in r++:
```cpp
Insert(1);
```
We've already seen it, but if you run this automapper, you'll notice something weird. It won't place tile `1` everywhere, but only on the tiles that aren't empty.<br/>
<br/>
Why is that? By default, if we don't provide any test for position `[0, 0]`, it will be created for us. Therefore, the above line is an equivalent of:
```cpp
Insert(1).If(
    IndexAt([0, 0]).IsFull()
);
```
We can prevent r++ from creating this rule by writing:
```cpp
Insert(1).NoDefaultPosRule();
```
If you were to run this automapper, it would fill the entire map.<br/>
<br/>
Another thing we can add to the rule is chance. This will tell the automapper to place a tile with some probability, so that even when our test passes, the tile might not be placed.<br/>
<br/>
In r++ there are 2 methods supported. We can either uniformly distribute the tiles we're inserting or we can use a percentage chance of our choice. Here's an example of both:
```cpp
Insert(1, 2, 3).Roll(); // <- uniform distribution
Insert(1, 2, 3).Chance(1, 30, 69); // <- 1% for 1, 30% for 2, 69% for 3
```
Important thing to note, is that you can give any amount of values to `Chance()` and they don't necessarily need to add up to `100`. In case when they exceed `100`, they will be normalized. Also if you give it less values than the tiles, it will keep rolling back to the beginning of the list. Here's an example:
```cpp
// less values
Insert(1, 2, 3).Chance(10); // <- 10% for 1, 2 and 3
Insert(1, 2, 3, 4, 5).Chance(5, 10); // <- 5% for 1, 10% for 2, 5% for 3, 10% for 4, 5% for 5

// values exceeding 100
Insert(1, 2, 3).Chance(40, 80, 80); // <- results in 20% for 1, 40% for 2 and 3
```
All of the functions mentioned above can be freely combined and swapped around, with an exception for `Insert`. For example:
```cpp
Insert(1, 2, 3).Chance(10).NoDefaultRule();
Insert(1, 2, 3).NoDefaultRule().Chance(10);
```
Both of these generate the same rule.

## Tests
Now that we have optional things out of the way, let's focus on the most important part of rules, which is `If`. This is where we're gonna be writing all of our tests.