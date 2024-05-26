# Life #

## Usage ##
```
 Runs the Game of Life simulation and captures the state in various ways - The given starting image is turned into black/white
 -i (number)                  maximum number of iterations (default 10000)
 -nl                          render the output on a new layer instead of replacing the original one
 -ch                          run one simulation per channel (RGB)
 -th (number%)                threshold for picking white/black (default 50%)
 -nh                          disable recording history trails
 -b (number%)                 brighten history pixels by amount
 -s                           Stop when population stabilizes for 10 iterations
 -w                           Let world wrap around at the edges

```

## Examples ##
|  | spider | scorpius | skull |
|--|--------|----------|-------|
| -i 1000 -b 70% -th 10% | ![Life-spider-1](img/Life-spider-1.png "Life-spider-1") | ![Life-scorpius-1](img/Life-scorpius-1.png "Life-scorpius-1") | ![Life-skull-1](img/Life-skull-1.png "Life-skull-1") |
| -i 1000 -b 70% -th 10% -w | ![Life-spider-2](img/Life-spider-2.png "Life-spider-2") | ![Life-scorpius-2](img/Life-scorpius-2.png "Life-scorpius-2") | ![Life-skull-2](img/Life-skull-2.png "Life-skull-2") |
| -i 1000 -b 70% -th 10% -w -ch | ![Life-spider-3](img/Life-spider-3.png "Life-spider-3") | ![Life-scorpius-3](img/Life-scorpius-3.png "Life-scorpius-3") | ![Life-skull-3](img/Life-skull-3.png "Life-skull-3") |
