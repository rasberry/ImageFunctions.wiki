# Swirl #

## Usage ##
```
 Smears pixels in a circle around a point
 -cx (number) (number)        Swirl center X and Y coordinate in pixels
 -cp (number[%]) (number[%])  Swirl center X and Y coordinate proportionally (default 50%,50%)
 -rx (number)                 Swirl radius in pixels
 -rp (number[%])              Swirl radius proportional to smallest image dimension (default 90%)
 -s (number)                  Number of rotations (default 0.9)
 -ccw                         Rotate Counter-clockwise. (default is clockwise)
 --sampler (name)             Use given (registered) sampler (defaults to nearest neighbor)
 --metric (name)              Use a (registered) distance metric (defaults to euclidean)

```

## Examples ##
|  | fractal | lego |
|--|---------|------|
| Default | ![Swirl-fractal-1](img/Swirl-fractal-1.png "Swirl-fractal-1") | ![Swirl-lego-1](img/Swirl-lego-1.png "Swirl-lego-1") |
| -rp 50% | ![Swirl-fractal-2](img/Swirl-fractal-2.png "Swirl-fractal-2") | ![Swirl-lego-2](img/Swirl-lego-2.png "Swirl-lego-2") |
| -s 2 | ![Swirl-fractal-3](img/Swirl-fractal-3.png "Swirl-fractal-3") | ![Swirl-lego-3](img/Swirl-lego-3.png "Swirl-lego-3") |
| -ccw | ![Swirl-fractal-4](img/Swirl-fractal-4.png "Swirl-fractal-4") | ![Swirl-lego-4](img/Swirl-lego-4.png "Swirl-lego-4") |
