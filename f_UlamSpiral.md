# UlamSpiral #

## Usage ##
```
 Creates an Ulam spiral graphic
 -p                           Color pixel if prime (true if -f not specified)
 -f                           Color pixel based on number of divisors; dot size is proportional to di
                              visor count
 -6m                          Color primes depending on if they are 6*m+1 or 6*m-1
 -cc (x,y)                    Center x,y coordinate (default 0,0)
 -m (Mapping)                 Mapping used to translate x,y into an index number (default spiral)
 -s (number)                  Spacing between points (default 1)
 -ds (number)                 Maximum dot size in pixels; decimals allowed (default 1.0)
 -dt (Dot)                    Dot used for drawing (default circle)
 -c1 (color)                  Color to be used depending on mode. (setting any of the colors is optio
                              nal)
 -c2 (color)                  Color to be used depending on mode. (setting any of the colors is optio
                              nal)
 -c3 (color)                  Color to be used depending on mode. (setting any of the colors is optio
                              nal)
 -c4 (color)                  Color to be used depending on mode. (setting any of the colors is optio
                              nal)

 Color Mappings:
 default                      c1=background  c2=primes
 -f                           c1=background  c2=primes  c3=composites
 -6m                          c1=background  c2=6m-1    c3=composites  c4=6m+1

 Available Mappings:
 1. Linear                    Linear mapping left to right, top to bottom
 2. Diagonal                  Diagonal winding from top left
 3. Spiral                    Spiral mapping inside to outside

 Available Dot Types:
 1. Blob                      Draws a spherical fading dot
 2. Circle                    Draws a regular circle
 3. Square                    Draws a regular square

```

## Examples ##
|  | Images |
|--|--------|
| Default | ![UlamSpiral-1](img/UlamSpiral-1.png "UlamSpiral-1") |
| -c1 white -c2 black | ![UlamSpiral-2](img/UlamSpiral-2.png "UlamSpiral-2") |
| -m 1 | ![UlamSpiral-3](img/UlamSpiral-3.png "UlamSpiral-3") |
| -m 2 | ![UlamSpiral-4](img/UlamSpiral-4.png "UlamSpiral-4") |
| -6m | ![UlamSpiral-5](img/UlamSpiral-5.png "UlamSpiral-5") |
| -f | ![UlamSpiral-6](img/UlamSpiral-6.png "UlamSpiral-6") |
| -f -s 2 -ds 20.0 | ![UlamSpiral-7](img/UlamSpiral-7.png "UlamSpiral-7") |
