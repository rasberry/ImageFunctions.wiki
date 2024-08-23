# PixelateDetails #

## Usage ##
```
 Creates areas of flat color by recursively splitting high detail chunks
 -p                           Use proportianally sized sections (default is square sized sections)
 -s (number[%])               Multiple or percent of image dimension used for splitting (default 2.0)
 -r (number[%])               Count or percent of sections to re-split (default 50%)

```

## Examples ##
|  | boy | building |
|--|-----|----------|
| Default | ![PixelateDetails-boy-1](img/PixelateDetails-boy-1.png "PixelateDetails-boy-1") | ![PixelateDetails-building-1](img/PixelateDetails-building-1.png "PixelateDetails-building-1") |
| -p | ![PixelateDetails-boy-2](img/PixelateDetails-boy-2.png "PixelateDetails-boy-2") | ![PixelateDetails-building-2](img/PixelateDetails-building-2.png "PixelateDetails-building-2") |
| -s 3 | ![PixelateDetails-boy-3](img/PixelateDetails-boy-3.png "PixelateDetails-boy-3") | ![PixelateDetails-building-3](img/PixelateDetails-building-3.png "PixelateDetails-building-3") |
| -r 3 | ![PixelateDetails-boy-4](img/PixelateDetails-boy-4.png "PixelateDetails-boy-4") | ![PixelateDetails-building-4](img/PixelateDetails-building-4.png "PixelateDetails-building-4") |
