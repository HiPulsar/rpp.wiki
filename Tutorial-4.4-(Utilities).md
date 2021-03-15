In this part, we will look at some of the utility functions and then create an automapper, that makes use of them.

## About utils
In r++ there are plenty of functions, which help us simplify our code. We will be mostly using them in combination with other functions. All of them are easy to distinguish, since their names start with `util:`. Let's have a look at some of them.

## util:RemoveRotation
Removes rotation from given indices.<br/>
<br/>
Example:
```cpp
int tile = util:RemoveRotation(1.VHR);
// same as
int tile = 1;
```

## util:Rotations
Returns given indices with all non-mirrored rotations: `N`, `R`, `VH`, `VHR`.<br/>
<br/>
Example:
```cpp
Insert(0).If(
    IndexAt([0, 0]).Is(util:Rotations(1))
);
// same as
Insert(0).If(
    IndexAt([0, 0]).Is(1.N, 1.R, 1.VH, 1.VHR)
);
```

## util:Mirrors
Returns given indices with all mirrored rotations: `V`, `H`, `VR`, `HR`.<br/>
<br/>
Example:
```cpp
Insert(0).If(
    IndexAt([0, 0]).Is(util:Mirrors(1))
);
// same as
Insert(0).If(
    IndexAt([0, 0]).Is(1.V, 1.H, 1.VR, 1.HR)
);
```

## util:All
Returns given indices with all rotations: `N`, `V`, `H`, `R`, `VH`, `VR`, `HR`, `VHR`.<br/>
<br/>
Example:
```cpp
Insert(0).If(
    IndexAt([0, 0]).Is(util:All(1))
);
// same as
Insert(0).If(
    IndexAt([0, 0]).Is(1.N, 1.V, 1.H, 1.R, 1.VH, 1.VR, 1.HR, 1.VHR)
);
```

## util:Negate
Negates given value or coordinate.<br/>
<br/>
Example:
```cpp
int v   = util:Negate(5);
coord c = util:Negate([v, 5]);
// same as
int v   = -5;
coord c = [5, -5];
```

## util:Copies
Generates N copies of the given value.<br/>
<br/>
Example:
```cpp
Insert(1, 1.V, 3).If(
    IndexAt([0, 0]).Is(g:mask)
).Chance(util:Copies(5, 2), 10);
// same as
Insert(1, 1.V, 3).If(
    IndexAt([0, 0]).Is(g:mask)
).Chance(5, 5, 10);
```

## util:PosRange
Generates all positions within given range.<br/>
<br/>
Example:
```cpp
Insert(0).If(IndexAt(util:PosRange(0_2, 0)).IsFull());
Insert(0).If(IndexAt(util:PosRange(0, 0_2)).IsFull());
Insert(0).If(IndexAt(util:PosRange(0_2, 0_2)).IsFull());
// same as
Insert(0).If(IndexAt([0, 0], [1, 0], [2, 0]).IsFull());
Insert(0).If(IndexAt([0, 0], [0, 1], [0, 2]).IsFull());
Insert(0).If(IndexAt([0, 0], [1, 0], [2, 0], [0, 1], [1, 1], [2, 1], [0, 2], [1, 2], [2, 2]).IsFull());
```

## Example
In this example, we will improve our automapper, which randomized silver 1x1 unhooks. This is how our rule looked like:
```cpp
Insert(silver1, silver2, silver3, silver4, silver5, silver6, silver7, silver8).If(
    IndexAt([0, 0]).Is(g:mask)
).Roll();
```
It's not bad, but we can make it better. Firstly we should consider renaming our tiles and splitting them into groups, based on their characteristics. This will help us better visualize our automapper:
```cpp
int silver1 = 2;
int silver2 = 16;
int silver3 = 17;
int silver4 = 32;

int silver:bolts1 = 1;
int silver:bolts2 = 18;

int silver:1tiny = 33;

int silver:4tiny = 34
```
Each of these groups will get its own treatment. We start by filling everything with a mask:
```cpp
Insert(g:mask);
```
Now let's think how to approach the randomization. We could make everything with a single `Insert`, but trust me it would be very messy and also pretty limiting. Sometimes it's better to split our code into smaller pieces and that's what we're gonna do here. We'll handle each group separately. We will write them in order, starting with the rarest one:
```cpp
Insert(silver:4tiny).If(
    IndexAt([0, 0]).Is(g:mask)
).Chance(2);
```
Because this tile looks the same with every rotation, we can simply ignore them. To get a nicer distribution, let's also test for duplicates:
```cpp
Insert(silver:4tiny).If(
    IndexAt([0, 0]).Is(g:mask).IsNotNextTo(this)
).Chance(2);
```
Next one will be a little bit tricky. If we look at a tile `33` and its rotations, we will notice that mirrored rotations seem almost identical to non-mirrored ones. We will count that as a duplicate and therefore we need to test them. In this case however, we can't use `this`.

todo...

## Full code
todo...