To close off this tutorial, we will look at some common mistakes, that could give you a headache.

## Example 1 - No rotation only
As we already know, in r++ there is a difference between no rotation and a rotation `N`, which represents no rotation. Sometimes we may need to check for `N` and intuitively we write:
```cpp
Insert(0).If(
    IndexAt([0, 0]).Is(1)
);
```
Then we run such automapper, and it turns out that it removes all tiles `1` instead of just `1` with no rotation. This happens a lot, so always remember to use `.N`:
```cpp
Insert(0).If(
    IndexAt([0, 0]).Is(1.N)
);
```

## Example 2 - Borders with overriding
We've already seen this one in the part about overriding, but we'll go through it again. This problem occurs, when we test for a specific tile. Let's say we have the following rule:
```cpp
Insert(1, 2, 3).If(
    IndexAt([0, 0]).IsWall(top)
).TestIndices(g:mask).Roll();
```

todo...

## Example 3 - Borders on empty tiles
todo...