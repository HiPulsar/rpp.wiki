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
All of the predefined runs follow this principle.<br/>
<br/>
Now let's have a look at all available runs and their settings.

## Filter
Leaves specified tiles and removes the rest.

### SetIndices
Sets the indices to filter.
```javascript
Filter().SetIndices(1, 3, 5);
```

Example:
```javascript
Filter().SetIndices(red, green);

Run().Filter();
```
![](https://github.com/Aerll/rpp/blob/main/wiki/6_filter.gif?raw=true)<br/>

## Shift
Shifts tiles by the specified offset.<br/>
<br/>
Example:
```javascript
Shift().SetOffset([21, 37]); // set the offset by which to shift. By default -> [0, 0]
Shift().SetIndices(1, 3, 5); // set the indices to shift. By default -> no indices

Run().Shift(); // create a run
```

## Checkerboard
Creates a check pattern over non empty tiles.<br/>
<br/>
Example:
```javascript
Checkerboard().SetSize([3, 3]); // set the size of the individual checker. By default -> [1, 1]
Checkerboard().SetIndices(1, 2); // set the indices to fill white and black checkers with. By default -> g:mask.N, g:mask.V

Run().Checkerboard(); // create a run
```

## Border
Builds a border around the shape.<br/>
<br/>
Example:
```javascript
todo...
```

## FillObjects
Fills all objects inserted using `InsertObject`.<br/>
<br/>
Example:
```javascript
// ... insert some objects

Run().FillObjects(); // create a run
```