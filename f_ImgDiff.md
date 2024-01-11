# ImgDiff #

## Usage ##
```
 Highlights differences between two images.
 By default differences are highlighted based on distance ranging from highlight color to white
 -o (number)[%]               Overlay highlight color at given opacity
 -i                           Match identical pixels instead of differences
 -x                           Output original pixels instead of highlighting them
 -c (color)                   Change highlight color (default is magenta)
 -m (metric)                  Use another (registered) distance metric (default Euclidean)
 -nl                          Create a third layer instead of replacing two with one

```

## Examples ##
|  | toes, toes-p | scorpius, scorpius-p |
|--|--------------|----------------------|
| Default | ![ImgDiff-toes-toes-p-1](img/ImgDiff-toes-toes-p-1.png "ImgDiff-toes-toes-p-1") | ![ImgDiff-scorpius-scorpius-p-1](img/ImgDiff-scorpius-scorpius-p-1.png "ImgDiff-scorpius-scorpius-p-1") |
| -i | ![ImgDiff-toes-toes-p-2](img/ImgDiff-toes-toes-p-2.png "ImgDiff-toes-toes-p-2") | ![ImgDiff-scorpius-scorpius-p-2](img/ImgDiff-scorpius-scorpius-p-2.png "ImgDiff-scorpius-scorpius-p-2") |
| -o 0.9 | ![ImgDiff-toes-toes-p-3](img/ImgDiff-toes-toes-p-3.png "ImgDiff-toes-toes-p-3") | ![ImgDiff-scorpius-scorpius-p-3](img/ImgDiff-scorpius-scorpius-p-3.png "ImgDiff-scorpius-scorpius-p-3") |
| -o 0.5 -c red | ![ImgDiff-toes-toes-p-4](img/ImgDiff-toes-toes-p-4.png "ImgDiff-toes-toes-p-4") | ![ImgDiff-scorpius-scorpius-p-4](img/ImgDiff-scorpius-scorpius-p-4.png "ImgDiff-scorpius-scorpius-p-4") |
