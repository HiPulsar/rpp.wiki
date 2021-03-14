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
In this example, we will improve our automapper, which randomized silver 1x1 unhooks. This is how our rule looks currently:
```cpp
Insert(silver1, silver2, silver3, silver4, silver5, silver6, silver7, silver8).If(
    IndexAt([0, 0]).Is(g:mask)
).Roll();
```
It's not bad, but we can make it better. Firstly we should consider placing rotated tiles as well. All of them except `silver8`, change with every rotation. Let's use a utility function to generate rotations for us:
```cpp
Insert(util:All(silver1, silver2, silver3, silver4, silver5, silver6, silver7), silver8).If(
    IndexAt([0, 0]).Is(g:mask)
).Roll();
```
todo...

## Full code
todo...