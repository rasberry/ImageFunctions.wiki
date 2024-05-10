# FloodFill #

## Usage ##
```
 Fills area(s) of color with another color
 -c (color)                   Fill color (default white)
 -p (x,y)                     Pick starting coordinate (can be specified multiple times)
 -i                           Replace pixels with ones taken the second layer
 -r (color)                   Treat all pixels of given color as starting points
 -s (number[%])               How similar pixels should be to match range: [-1.0,1.0] (default 100%)
 -f (type)                    Use specified fill method (default BreadthFirst)
 -m (type)                    Use specified mapping method (default Horizontal)
 --metric (name)              Use a (registered) distance metric (defaults to euclidean)

 Fill Type:
 0. BreadthFirst
 1. DepthFirst

 Map Type:
 0. Horizontal
 1. Vertical
 2. Random
 3. Coordinate

```

## Examples ##
|  |
|--|
