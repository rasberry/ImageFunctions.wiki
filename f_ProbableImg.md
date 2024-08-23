# ProbableImg #

## Usage ##
```
 Generate a new image using a probability profile based on the input image
 -n (number)                  Max Number of start nodes (defaults to 1 or number of -pp/-xy options)
 -rs (seed)                   Options number seed for the random number generator
 -xy (number) (number)        Add a start node (in pixels) - multiple allowed
 -pp (number[%]) (number[%])  Add a start node (by proportion) - multiple allowed
 -alt                         Use alternate rendering uses slightly less memory

```

## Examples ##
|  | cookie | flower | harddrive |
|--|--------|--------|-----------|
| -rs 321 | ![ProbableImg-cookie-1](img/ProbableImg-cookie-1.png "ProbableImg-cookie-1") | ![ProbableImg-flower-1](img/ProbableImg-flower-1.png "ProbableImg-flower-1") | ![ProbableImg-harddrive-1](img/ProbableImg-harddrive-1.png "ProbableImg-harddrive-1") |
| -rs 321 -n 5 | ![ProbableImg-cookie-2](img/ProbableImg-cookie-2.png "ProbableImg-cookie-2") | ![ProbableImg-flower-2](img/ProbableImg-flower-2.png "ProbableImg-flower-2") | ![ProbableImg-harddrive-2](img/ProbableImg-harddrive-2.png "ProbableImg-harddrive-2") |
| -rs 321 -pp 50% 50% | ![ProbableImg-cookie-3](img/ProbableImg-cookie-3.png "ProbableImg-cookie-3") | ![ProbableImg-flower-3](img/ProbableImg-flower-3.png "ProbableImg-flower-3") | ![ProbableImg-harddrive-3](img/ProbableImg-harddrive-3.png "ProbableImg-harddrive-3") |
| -rs 321 -pp 50% 50% -alt | ![ProbableImg-cookie-4](img/ProbableImg-cookie-4.png "ProbableImg-cookie-4") | ![ProbableImg-flower-4](img/ProbableImg-flower-4.png "ProbableImg-flower-4") | ![ProbableImg-harddrive-4](img/ProbableImg-harddrive-4.png "ProbableImg-harddrive-4") |
