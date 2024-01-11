# AllColors #

## Usage ##
```
 Creates an image with every possible 24-bit color ordered by chosen pattern.
 -p (pattern)                 Sort by Pattern (default BitOrder)
 -s (space)                   Sort by color space components (instead of pattern)
 -so (n,...)                  Change priority order of components (default 1,2,3,4)
 -ps                          Use multi-threaded sort function instead of regular sort
 -o (number)[%]               Color Offset to use (should be between 0% nad 100%
 -on (number)                 Absolute Color Offset to use (should be between -2147483648 and 2147483647
 -l / --legacy                Use original (legacy) algorithm

 Available Patterns
  0. None
  1. BitOrder                 Numeric order
  2. AERT                     AERT brightness
  3. HSP                      HSP color model brightness
  4. WCAG2                    WCAG2 relative luminance
  5. SMPTE240M                Luminance SMPTE 240M (1999)
  6. Luminance709             Luminance BT.709
  7. Luminance601             Luminance BT.601
  8. Luminance2020            Luminance BT.2020
  9. Spiral16Order
 10. Spiral4kOrder

 Available Spaces
 0. None
 1. RGB
 2. HSV
 3. HSL
 4. HSI
 5. YCbCr
 6. CieXyz
 7. Cmyk

```

## Examples ##
|  | Images |
|--|--------|
| Default | ![AllColors-0](img/AllColors-0.png "AllColors-0") |
| -l | ![AllColors-1](img/AllColors-1.png "AllColors-1") |
| -s RGB -so 1,2,3 -on 427296640 | ![AllColors-2](img/AllColors-2.png "AllColors-2") |
| -s RGB -so 1,2,3 -l | ![AllColors-3](img/AllColors-3.png "AllColors-3") |
| -s Cmyk -so 1,2,3 | ![AllColors-4](img/AllColors-4.png "AllColors-4") |
| -s HSV -so 2,1,3 | ![AllColors-5](img/AllColors-5.png "AllColors-5") |
| -s YCbCr -so 1,2,3 | ![AllColors-6](img/AllColors-6.png "AllColors-6") |
| -s YCbCr -so 3,2,1 | ![AllColors-7](img/AllColors-7.png "AllColors-7") |
