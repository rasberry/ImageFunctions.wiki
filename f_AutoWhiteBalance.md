# AutoWhiteBalance #

## Usage ##
```
 Balances the image by stretching the color channels separately. The process 'trims' the color histogram removing sections of low color use at the top and bottom of the range then stretching the remaining colors to fill the space
 -p (number[%])               Threshold for discarding infrequently used colors (default 0.05%)
 -b (number)                  Number of buckets to use for histogram (default 256)
 -a                           Also stretch alpha channel

```

## Examples ##
|  | cloud | road |
|--|-------|------|
| Default | ![AutoWhiteBalance-cloud-1](img/AutoWhiteBalance-cloud-1.png "AutoWhiteBalance-cloud-1") | ![AutoWhiteBalance-road-1](img/AutoWhiteBalance-road-1.png "AutoWhiteBalance-road-1") |
| -p 0.5% | ![AutoWhiteBalance-cloud-2](img/AutoWhiteBalance-cloud-2.png "AutoWhiteBalance-cloud-2") | ![AutoWhiteBalance-road-2](img/AutoWhiteBalance-road-2.png "AutoWhiteBalance-road-2") |
| -b 8 | ![AutoWhiteBalance-cloud-3](img/AutoWhiteBalance-cloud-3.png "AutoWhiteBalance-cloud-3") | ![AutoWhiteBalance-road-3](img/AutoWhiteBalance-road-3.png "AutoWhiteBalance-road-3") |
