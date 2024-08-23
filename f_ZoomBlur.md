# ZoomBlur #

## Usage ##
```
 Blends rays of pixels to produce a 'zoom' effect
 -z (number[%])               Zoom amount (default 1.1)
 -cc (number) (number)        Coordinates of zoom center in pixels
 -cp (number[%]) (number[%])  Coordinates of zoom center by proportion (default 50% 50%)
 --sampler (name)             Use given (registered) sampler (defaults to nearest neighbor)
 --metric (name)              Use a (registered) distance metric (defaults to euclidean)

```

## Examples ##
|  | zebra | boy | building | creek |
|--|-------|-----|----------|-------|
| Default | ![ZoomBlur-zebra-1](img/ZoomBlur-zebra-1.png "ZoomBlur-zebra-1") | ![ZoomBlur-boy-1](img/ZoomBlur-boy-1.png "ZoomBlur-boy-1") | ![ZoomBlur-building-1](img/ZoomBlur-building-1.png "ZoomBlur-building-1") | ![ZoomBlur-creek-1](img/ZoomBlur-creek-1.png "ZoomBlur-creek-1") |
| -z 3 | ![ZoomBlur-zebra-2](img/ZoomBlur-zebra-2.png "ZoomBlur-zebra-2") | ![ZoomBlur-boy-2](img/ZoomBlur-boy-2.png "ZoomBlur-boy-2") | ![ZoomBlur-building-2](img/ZoomBlur-building-2.png "ZoomBlur-building-2") | ![ZoomBlur-creek-2](img/ZoomBlur-creek-2.png "ZoomBlur-creek-2") |
