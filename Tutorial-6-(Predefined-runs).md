## Predefined runs
r++ comes with a set of common runs, which can be used to quickly create basic automappers, without having to worry about the logic. Unlike other functions we've used so far, these runs don't take any arguments. Instead we set them up beforehand, which is done to improve readability. After we generate a predefined run, all of its settings are reset.

## Filter
Removes all tiles that aren't specified.<br/>
<br/>
Example:
```javascript
Filter().SetIndices(1, 3, 5); // set the indices to filter. By default -> no indices

Run().Filter(); // create a run
```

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