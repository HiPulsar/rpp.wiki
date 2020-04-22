In this tutorial, you'll learn about a `Config` function, which we will later use to improve our randomizing automapper.

## Config
`Config` is a function, which allows us to provide a bunch of settings. Those settings modify the way `Insert` or `IndexAt` work.<br/>
<br/>
Here's a complete list of settings for `Insert.Config`:
* `s:insertAllRotations` inserts all rotations.
* `s:insertOnlyRotations` inserts only not mirrored rotations.
* `s:insertOnlyMirrors` inserts only mirrored rotations.
* `s:insertV` inserts only `V`.
* `s:insertH` inserts only `H`.
* `s:insertR` inserts only `R`.
* `s:insertN` inserts only `N`.
* `s:insertVH` inserts only `VH`.
* `s:insertVR` inserts only `VR`.
* `s:insertHR` inserts only `HR`.
* `s:insertVHR` inserts only `VHR`.

And for `IndexAt.Config`:
* `s:checkAllRotations` tests all rotations.
* `s:checkOnlyRotations` tests only not mirrored rotations.
* `s:checkOnlyMirrors` tests only mirrored rotations.
* `s:checkV` tests only `V`.
* `s:checkH` tests only `H`.
* `s:checkR` tests only `R`.
* `s:checkN` tests only `N`.
* `s:checkVH` tests only `VH`.
* `s:checkVR` tests only `VR`.
* `s:checkHR` tests only `HR`.
* `s:checkVHR` tests only `VHR`.

These settings apply to all of the indices passed to all of the functions in the chain.<br/>
<br/>
Let's have a look at some examples of `Insert.Config`:
```cpp
Insert(1, 2, 3).Config(s:insertAllRotations);
Insert(1, 2, 3).Config(s:insertV, s:insertH, s:insertR);
```
* first line will produce rules for: `1`, `1.V`, `1.H`, `1.R`, `1.VH`, `1.VR`, `1.HR`, `1.VHR`, `2`, `2.V`, ... and so on.
* second line will produce rules for: `1.V`, `1.H`, `1.R`, `2.V`, `2.H`, `2.R`, `3.V`, `3.H`, `3.R`.

> Note: _these rules are not guaranteed to be in this exact order._

The same applies to `IndexAt.Config`:
```cpp
IndexAt([0, 0]).Config(s:checkAllRotations).Is(1, 2, 3);
IndexAt([0, 0]).Config(s:checkV, s:checkH, s:checkR).Is(1, 2, 3);
```
* first line will produce pos rules for: `1`, `1.V`, `1.H`, `1.R`, `1.VH`, `1.VR`, `1.HR`, `1.VHR`, `2`, `2.V`, ... and so on.
* second line will produce pos rules for: `1.V`, `1.H`, `1.R`, `2.V`, `2.H`, `2.R`, `3.V`, `3.H`, `3.R`.

We can also combine both:
```cpp
Insert(1, 2, 3).Config(s:insertV, s:insertH).If(
  IndexAt([0, 0]).Config(s:checkR, s:checkN).Is(1, 2, 3)
);
```
Now let's see this in practice.

## Example
If you look at our last automapper, you'll notice, that we can in fact make use of `Config` and make the code much shorter.<br/>
<br/>
Instead of writing:
```cpp
Insert(
  silver:1, silver:1.V, silver:1.H, silver:1.R, silver:1.VH, silver:1.VR, silver:1.HR, silver:1.VHR
).Chance(silver:chance);
```
We can simply write:
```cpp
Insert(silver:1).Config(s:insertAllRotations).Chance(silver:chance);
```
Even better, we can throw all variables into a single `Insert` call and let the **base.r** do the rest for us:
```cpp
Insert(
  silver:1, silver:2, silver:3, silver:4, silver:5, silver:6, silver:7, silver:8
).Config(s:insertAllRotations).Chance(silver:chance);
```
Which will do the exact same thing as this:
```cpp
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
```
Now we just need to apply the same idea to other automappers for gold and bronze tiles. And voila, our code is now 21 lines shorter.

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
  silver:1, silver:2, silver:3, silver:4, silver:5, silver:6, silver:7, silver:8
).Config(s:insertAllRotations).Chance(silver:chance);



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
  gold:1, gold:2, gold:3, gold:4, gold:5, gold:6, gold:7, gold:8
).Config(s:insertAllRotations).Chance(gold:chance);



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
  bronze:1, bronze:2, bronze:3, bronze:4, bronze:5, bronze:6, bronze:7, bronze:8
).Config(s:insertAllRotations).Chance(bronze:chance);
```