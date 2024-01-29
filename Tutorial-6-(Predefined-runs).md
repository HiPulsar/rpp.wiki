## Predefined runs
r++ comes with a set of common runs, which can be used to quickly create basic automappers, without having to worry about the logic.

## Usage
Unlike the functions we've used so far, predefined runs don't take any arguments. Instead we set them up beforehand:
```javascript
Filter().SetIndices(1, 3, 5);

Run().Filter(); // this run is gonna filter tiles 1, 3 and 5
```
One thing to note here, is that calling a run resets its state. If we let's say wanted to filter the same tiles again, we would need to set them once more:
```javascript
Filter().SetIndices(1, 3, 5);
Run().Filter();
// no tiles are set at this point, we need to set them again

Filter().SetIndices(1, 3, 5);
Run().Filter();
```
All of the predefined runs follow this principle.

## Filter
Leaves specified tiles and removes the rest.

### SetIndices
Sets the tiles to filter.
```javascript
Filter().SetIndices(1, 3, 5);
```
Default: `empty`

### Example
```javascript
Filter().SetIndices(red, green);

Run().Filter();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_filter.gif?raw=true)<br/>

## Randomize
Randomizes tiles over the specified filler. If probabilities do not add up to a 100, the filler will be present after the run.

### SetIndices
Sets the tiles to randomize.
```javascript
Randomize().SetIndices(1, 2, 3);
```
Default: `empty`

### SetFill
Sets the filler tile.
```javascript
Randomize().SetFill(1);
```
Default: `g:mask.N`

### SetSpacing
Sets the spacing between the tiles.
```javascript
Randomize().SetSpacing(5);
```
Default: `0`

### SetIncludeEdges
Sets whether or not to include edges.
```javascript
Randomize().SetIncludeEdges(false);
```
Default: `true`

### SetTestIndices
Sets the tiles to randomize over.
```javascript
Randomize().SetTestIndices(1, 3, 5);
```
Default: `empty`

### SetChance
Sets the probabilities for each tile. By default tiles are uniformly distributed.
```javascript
Randomize().SetChance(1, 30, 69);
```
Default: `empty`

### Example
```javascript
Randomize().SetIndices(red, green);
Randomize().SetFill(blue);
Randomize().SetTestIndices(yellow);
Randomize().SetChance(25);

Run().Randomize();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_randomize.gif?raw=true)<br/>

## Shift
Moves tiles by the specified offset.

### SetOffset
Sets the offset by which to move tiles.
```javascript
Shift().SetOffset([21, 37]);
```
Default: `[0, 0]`

### SetIndices
Sets the tiles to shift.
```javascript
Shift().SetIndices(1, 3, 5);
```
Default: `empty`

### Example
```javascript
Shift().SetOffset([-1, -1]);
Shift().SetIndices(red);

Run().Shift();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_shift.gif?raw=true)<br/>

## Checkerboard
Creates a check pattern over non empty tiles.

### SetSize
Sets the size of the individual checker.
```javascript
Checkerboard().SetSize([3, 3]);
```
Default: `[1, 1]`

### SetIndices
Sets the tiles to fill white and black checkers with.
```javascript
Checkerboard().SetIndices(1, 2);
```
Default: `g:mask.N`, `g:mask.V`

### Example
```javascript
Checkerboard().SetSize([2, 1]);
Checkerboard().SetIndices(red, green);

Run().Checkerboard();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_checkerboard.gif?raw=true)<br/>

## Border
Builds a border around the shape.

### SetWall
Sets the tile for a wall. We can choose 1 out of 4 walls: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetWall(red, top);
Border().SetWall(red, bottom);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwall.gif?raw=true)<br/>

### SetWallFrom
Sets the tiles for all walls by rotating the given tile. We can choose 1 out of 4 walls: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetWallFrom(1, top);
```
Default: `-1`

### SetOuter
Sets the tile for an outer corner. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuter(red, topLeft);
Border().SetOuter(red, bottomRight);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetouter.gif?raw=true)<br/>

### SetOuterFrom
Sets the tiles for all outer corners by rotating the given tile. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuterFrom(1, topLeft);
```
Default: `-1`

### SetInner
Sets the tile for an inner corner. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetInner(red, topLeft);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetinner.gif?raw=true)<br/>

### SetInnerFrom
Sets the tiles for all inner corners by rotating the given tile. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetInnerFrom(1, topLeft);
```
Default: `-1`

### SetDiagonal
Sets the tile for a diagonal inner corner. We can choose 1 out of 2 diagonals: `topLeft` or `bottomRight`, `topRight` or `bottomLeft`.
```javascript
Border().SetDiagonal(red, topLeft);
// same as
Border().SetDiagonal(red, bottomRight);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdiagonal.gif?raw=true)<br/>

### SetDiagonalFrom
Sets the tiles for all diagonal inner corners by rotating the given tile. We can choose 1 out of 2 diagonals: `topLeft` or `bottomRight`, `topRight` or `bottomLeft`.
```javascript
Border().SetDiagonalFrom(1, topLeft);
// same as
Border().SetDiagonalFrom(1, bottomRight);
```
Default: `-1`

### SetIShape
Sets the tile for an I shape. We can choose 1 out of 2 orientations: `vertical`, `horizontal`.
```javascript
Border().SetIShape(red, vertical);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetishape.gif?raw=true)<br/>

### SetIShapeFrom
Sets the tiles for all I shapes by rotating the given tile. We can choose 1 out of 2 orientations: `vertical`, `horizontal`.
```javascript
Border().SetIShapeFrom(1, vertical);
```
Default: `-1`

### SetUShape
Sets the tile for a U shape. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetUShape(red, left);
Border().SetUShape(red, right);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetushape.gif?raw=true)<br/>

### SetUShapeFrom
Sets the tiles for all U shapes by rotating the given tile. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetUShapeFrom(1, left);
```
Default: `-1`

### SetLShape
Sets the tile for an L shape. We can choose 1 out of 4 orientations: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetLShape(red, bottomLeft);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetlshape.gif?raw=true)<br/>

### SetLShapeFrom
Sets the tiles for all L shapes by rotating the given tile. We can choose 1 out of 4 orientations: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetLShapeFrom(1, bottomLeft);
```
Default: `-1`

### SetTShape
Sets the tile for a T shape. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetTShape(red, top);
Border().SetTShape(red, bottom);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersettshape.gif?raw=true)<br/>

### SetTShapeFrom
Sets the tiles for all T shapes by rotating the given tile. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetTShapeFrom(1, top);
```
Default: `-1`

### SetWallToIShape
Sets the tile for a shape transitioning from a wall to an I shape. We can choose 1 out of 4 walls: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetWallToIShape(red, top);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwalltoishape.gif?raw=true)<br/>

### SetWallToIShapeFrom
Sets the tiles for all shapes transitioning from a wall to an I shape, by rotating the given tile. We can choose 1 out of 4 walls: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetWallToIShapeFrom(1, top);
```
Default: `-1`

### SetOuterToIShape
Sets the tile for a shape transitioning from an outer corner to an I shape. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`, combined with 1 out of 2 orientations for an I shape: `vertical`, `horizontal`.
```javascript
Border().SetOuterToIShape(red, topRight, horizontal);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertoishape.gif?raw=true)<br/>

### SetOuterToIShapeFrom
Sets the tiles for all shapes transitioning from an outer corner to an I shape, by rotating the given tile. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`, combined with 1 out of 2 orientations for an I shape: `vertical`, `horizontal`.
```javascript
Border().SetOuterToIShapeFrom(1, topRight, horizontal);
```
Default: `-1`

### SetOuterToDoubleIShape
Sets the tile for a shape transitioning from an outer corner to both I shapes. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuterToDoubleIShape(red, topLeft);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertodoubleishape.gif?raw=true)<br/>

### SetOuterToDoubleIShapeFrom
Sets the tiles for all shapes transitioning from an outer corner to both I shapes, by rotating the given tile. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuterToDoubleIShapeFrom(1, topLeft);
```
Default: `-1`

### SetCross
Sets the tile for a cross shape.
```javascript
Border().SetCross(red);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetcross.gif?raw=true)<br/>

### SetDot
Sets the tile for a dot shape.
```javascript
Border().SetDot(red);
```
Default: `-1`<br/><br/>
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdot.gif?raw=true)<br/>

### SetFill
Sets the filler tile.
```javascript
Border().SetFill(1);
```
Default: `-1`

### SetTestIndices
Sets the tiles to test for when building a border.
```javascript
Border().SetTestIndices(1, 3, 5);
```
Default: `empty`

### Example
```javascript
Border().SetWallFrom(red, top);
Border().SetOuterFrom(green, topLeft);
Border().SetInnerFrom(blue, topLeft);

Run().Border();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_border.gif?raw=true)<br/>

## FillObjects
Builds all objects inserted using `InsertObject`.

### Example
```javascript
InsertObject(blue:2x2, red:2x2).If(
    Object().HasSpace().TestIndices(yellow)
).Roll();

Run().FillObjects();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_fillobjects.gif?raw=true)<br/>

## Example
In this example we will remake the `grass_main` automapper from [Tutorial 4.2](https://github.com/Aerll/rpp/wiki/Tutorial-4.2-(Tests)#full-code) and make use of predefined runs.

We will start with a `Border` run. Instead of writing a bunch of rules ourselves, we will simply set up tiles for each part of the border we're interested in:
```javascript
Border().SetFill(dirt);

Border().SetWall(wall:top, top);
Border().SetWall(wall:right, right);
...

Border().SetOuter(outer:topLeft, topLeft);
Border().SetOuter(outer:topRight, topRight);
...

Border().SetInner(inner:topLeft, topLeft);
Border().SetInner(inner:topRight, topRight);
...
```
This approach gives us the exact same result, while also being less error-prone and much easier to read.

After we're done setting up our tiles, we simply create a run:
```javascript
Run().Border();
```
> Note: _calling `NewRun` beforehand is not required._

Now that we have our border in place, we can proceed to randomizing bones. To do that, we will make use of a `Randomize` run. Let's set it up in a way, that gives us a nearly identical result:
```javascript
Randomize().SetIndices(bone:1, bone:2, bone:3, bone:4, bone:5);
Randomize().SetFill(dirt);
Randomize().SetTestIndices(dirt);
Randomize().SetChance(0.4);
Randomize().SetSpacing(1);
Randomize().SetIncludeEdges(false);
```
Now all that's left to do, is to create a run:
```javascript
Run().Randomize();
```
And that's it. Without writing a single bit of logic, we've created a fully functional automapper.

## Full code
```javascript
#include "base.r"
#output "grass_main.rules"

int dirt = 1;
int bone:1 = 2;
int bone:2 = 3;
int bone:3 = 66;
int bone:4 = 67;
int bone:5 = 68;

int wall:top    = 16;
int wall:right  = 17;
int wall:bottom = 18;
int wall:left   = 19;

int outer:topLeft     = 32;
int outer:topRight    = 33;
int outer:bottomRight = 34;
int outer:bottomLeft  = 35;

int inner:topLeft     = 48;
int inner:topRight    = 49;
int inner:bottomRight = 50;
int inner:bottomLeft  = 51;

AutoMapper("GrAss");

// place walls
Border().SetFill(dirt);

Border().SetWall(wall:top, top);
Border().SetWall(wall:right, right);
Border().SetWall(wall:bottom, bottom);
Border().SetWall(wall:left, left);

Border().SetOuter(outer:topLeft, topLeft);
Border().SetOuter(outer:topRight, topRight);
Border().SetOuter(outer:bottomRight, bottomRight);
Border().SetOuter(outer:bottomLeft, bottomLeft);

Border().SetInner(inner:topLeft, topLeft);
Border().SetInner(inner:topRight, topRight);
Border().SetInner(inner:bottomRight, bottomRight);
Border().SetInner(inner:bottomLeft, bottomLeft);

Run().Border();

// randomize bones
Randomize().SetIndices(bone:1, bone:2, bone:3, bone:4, bone:5);
Randomize().SetFill(dirt);
Randomize().SetTestIndices(dirt);
Randomize().SetChance(0.4);
Randomize().SetSpacing(1);
Randomize().SetIncludeEdges(false);

Run().Randomize();
```
