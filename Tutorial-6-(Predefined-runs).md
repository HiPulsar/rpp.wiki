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
Border().SetWall(green, bottom);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwall.gif?raw=true)<br/>

### SetWallFrom
Sets the tiles for all walls by rotating the given tile. We can choose 1 out of 4 walls: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetWallFrom(red, top);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwallfrom.gif?raw=true)<br/>

### SetOuter
Sets the tile for an outer corner. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuter(red, topLeft);
Border().SetOuter(green, bottomRight);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetouter.gif?raw=true)<br/>

### SetOuterFrom
Sets the tiles for all outer corners by rotating the given tile. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuterFrom(red, topLeft);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetouterfrom.gif?raw=true)<br/>

### SetInner
Sets the tile for an inner corner. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetInner(red, topLeft);
Border().SetInner(green, bottomRight);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetinner.gif?raw=true)<br/>

### SetInnerFrom
Sets the tiles for all inner corners by rotating the given tile. We can choose 1 out of 4 corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetInnerFrom(red, topLeft);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetinnerfrom.gif?raw=true)<br/>

### SetDiagonal
Sets the tile for a diagonal inner corner. We can choose 1 out of 2 diagonals: `topLeft` or `bottomRight`, `topRight` or `bottomLeft`.
```javascript
Border().SetDiagonal(red, topLeft);
// same as
Border().SetDiagonal(red, bottomRight);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdiagonal.gif?raw=true)<br/>

### SetDiagonalFrom
Sets the tiles for all diagonal inner corners by rotating the given tile. We can choose 1 out of 2 diagonals: `topLeft` or `bottomRight`, `topRight` or `bottomLeft`.
```javascript
Border().SetDiagonalFrom(red, topLeft);
// same as
Border().SetDiagonalFrom(red, bottomRight);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdiagonalfrom.gif?raw=true)<br/>

### SetIShape
Sets the tile for an I shape. We can choose 1 out of 2 orientations: `vertical`, `horizontal`.
```javascript
Border().SetIShape(red, horizontal);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetishape.gif?raw=true)<br/>

### SetIShapeFrom
Sets the tiles for all I shapes by rotating the given tile. We can choose 1 out of 2 orientations: `vertical`, `horizontal`.
```javascript
Border().SetIShapeFrom(red, horizontal);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetishapefrom.gif?raw=true)<br/>

### SetUShape
Sets the tile for a U shape. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetUShape(red, left);
Border().SetUShape(green, right);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetushape.gif?raw=true)<br/>

### SetUShapeFrom
Sets the tiles for all U shapes by rotating the given tile. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetUShapeFrom(red, right);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetushapefrom.gif?raw=true)<br/>

### SetLShape
Sets the tile for an L shape. We can choose 1 out of 4 orientations: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetLShape(red, topLeft);
Border().SetLShape(green, bottomRight);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetlshape.gif?raw=true)<br/>

### SetLShapeFrom
Sets the tiles for all L shapes by rotating the given tile. We can choose 1 out of 4 orientations: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetLShapeFrom(red, topLeft);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetlshapefrom.gif?raw=true)<br/>

### SetTShape
Sets the tile for a T shape. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetTShape(red, top);
Border().SetTShape(green, bottom);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersettshape.gif?raw=true)<br/>

### SetTShapeFrom
Sets the tiles for all T shapes by rotating the given tile. We can choose 1 out of 4 orientations: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetTShapeFrom(red, top);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersettshapefrom.gif?raw=true)<br/>

### SetWallToIShape
Sets the tile for a shape transitioning from a wall to an I shape. We can choose 1 out of 4 walls: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetWallToIShape(red, left);
Border().SetWallToIShape(green, right);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwalltoishape.gif?raw=true)<br/>

### SetWallToIShapeFrom
Sets the tiles for all shapes transitioning from a wall to an I shape, by rotating the given tile. We can choose 1 out of 4 walls: `top`, `left`, `bottom`, `right`.
```javascript
Border().SetWallToIShapeFrom(red, left);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwalltoishapefrom.gif?raw=true)<br/>

### SetOuterToIShape
Sets the tile for a shape transitioning from an outer corner to an I shape. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`, combined with 1 out of 2 orientations for an I shape: `vertical`, `horizontal`.
```javascript
Border().SetOuterToIShape(red, topLeft, horizontal);
Border().SetOuterToIShape(green, topRight, vertical);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertoishape.gif?raw=true)<br/>

### SetOuterToIShapeFrom
Sets the tiles for all shapes transitioning from an outer corner to an I shape, by rotating the given tile. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`, combined with 1 out of 2 orientations for an I shape: `vertical`, `horizontal`.
```javascript
Border().SetOuterToIShapeFrom(red, topLeft, horizontal);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertoishapefrom.gif?raw=true)<br/>

### SetOuterToDoubleIShape
Sets the tile for a shape transitioning from an outer corner to both I shapes. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuterToDoubleIShape(red, topLeft);
Border().SetOuterToDoubleIShape(green, bottomRight);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertodoubleishape.gif?raw=true)<br/>

### SetOuterToDoubleIShapeFrom
Sets the tiles for all shapes transitioning from an outer corner to both I shapes, by rotating the given tile. We can choose 1 out of 4 outer corners: `topLeft`, `bottomLeft`, `topRight`, `bottomRight`.
```javascript
Border().SetOuterToDoubleIShapeFrom(red, topLeft);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertodoubleishapefrom.gif?raw=true)<br/>

### SetCross
Sets the tile for a cross shape.
```javascript
Border().SetCross(red);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetcross.gif?raw=true)<br/>

### SetDot
Sets the tile for a dot shape.
```javascript
Border().SetDot(red);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdot.gif?raw=true)<br/>

### SetFill
Sets the filler tile.
```javascript
Border().SetFill(red);
```
Default: `-1`

### SetTestIndices
Sets the tiles to test for when building a border.
```javascript
Border().SetTestIndices(green, red);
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
    Object().HasSpace()
).Roll();

Run().FillObjects();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_fillobjects.gif?raw=true)<br/>