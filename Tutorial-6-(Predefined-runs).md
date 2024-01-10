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
// no indices are set at this point, we need to set them again

Filter().SetIndices(1, 3, 5);
Run().Filter();
```
All of the predefined runs follow this principle.

## Filter
Leaves specified tiles and removes the rest.

### SetIndices
Sets the indices to filter.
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

## Shift
Moves tiles by the specified offset.

### SetOffset
Sets the offset by which to move tiles.
```javascript
Shift().SetOffset([21, 37]);
```
Default: `[0, 0]`

### SetIndices
Sets the indices to shift.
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
Sets the indices to fill white and black checkers with.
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
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdiagonal.gif?raw=true)<br/>

### SetDiagonalFrom
Sets the tiles for all diagonal inner corners by rotating the given tile. We can choose 1 out of 2 diagonals: `topLeft` or `bottomRight`, `topRight` or `bottomLeft`.
```javascript
Border().SetDiagonalFrom(red, topLeft);
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdiagonalfrom.gif?raw=true)<br/>

### SetIShape
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetishape.gif?raw=true)<br/>

### SetIShapeFrom
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetishapefrom.gif?raw=true)<br/>

### SetUShape
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetushape.gif?raw=true)<br/>

### SetUShapeFrom
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetushapefrom.gif?raw=true)<br/>

### SetLShape
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetlshape.gif?raw=true)<br/>

### SetLShapeFrom
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetlshapefrom.gif?raw=true)<br/>

### SetTShape
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersettshape.gif?raw=true)<br/>

### SetTShapeFrom
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersettshapefrom.gif?raw=true)<br/>

### SetWallToIShape
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwalltoishape.gif?raw=true)<br/>

### SetWallToIShapeFrom
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetwalltoishapefrom.gif?raw=true)<br/>

### SetOuterToIShape
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertoishape.gif?raw=true)<br/>

### SetOuterToIShapeFrom
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertoishapefrom.gif?raw=true)<br/>

### SetOuterToDoubleIShape
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertodoubleishape.gif?raw=true)<br/>

### SetOuterToDoubleIShapeFrom
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetoutertodoubleishapefrom.gif?raw=true)<br/>

### SetCross
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetcross.gif?raw=true)<br/>

### SetDot
todo...
```javascript
todo...
```
Default: `-1`
![](https://github.com/Aerll/rpp/blob/main/wiki/6_bordersetdot.gif?raw=true)<br/>

### SetFill
todo...
```javascript
todo...
```
Default: `-1`

### SetTestIndices
todo...
```javascript
todo...
```
Default: `empty`

### Example
```javascript
todo...
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_border.gif?raw=true)<br/>

## FillObjects
Builds all objects inserted using `InsertObject`.<br/>
<br/>
Example:
```javascript
InsertObject(blue:2x2).If(
    Object().HasSpace()
);

Run().FillObjects();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_fillobjects.gif?raw=true)<br/>