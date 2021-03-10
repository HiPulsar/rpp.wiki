In this part, we will look at some of the utility functions and then create an automapper, that makes use of them.

## About utils
In r++ there are plenty of functions, which help us simplify our code. We will be mostly using them in combination with other functions. All of them are easy to distinguish, since their names start with `util:`. Let's have a look at some of them.

## util:RemoveRotation
Removes rotation from given indices.<br/>
<br/>
Example:
```cpp
int tile = 1.VHR;
Insert(tile).If(
    IndexAt([0, 0]).Is(util:RemoveRotation(tile))
);
// same as
Insert(1.VHR).If(
    IndexAt([0, 0]).Is(1)
);
```

## util:Rotations
Returns indices with all of the rotations

todo...