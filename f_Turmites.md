# Turmites #

## Usage ##
```
 Turing machine mites/ants. see https://en.wikipedia.org/wiki/Turmite
 -p (Pattern)                 LR pattern string. See below for full language (default 'LR')
 -e (EdgeRule)                Change edge handling rule (default Wrap)
 -s (x,y)                     Starting location of turmite (defaults to center coordinate)
 -i (number)                  Number of iterations (default 1000)

 Available Edge Rules:
 0. None
 1. Wrap                      Wrap around to the other side
 2. Reflect                   Turn around at the edge

 Pattern language:
  The pattern language consist of a string of characters used to decide which action to take.
  Adding a number after the letter will repeat that rule. For example R3 is the same as RRR.

  L                           Make a left turn (counterclock-wise)
  R                           Make a right turn (clock-wise)
  U                           Turn around (180 degree turn)
  F                           Continue forward (no turn)
  N                           Point north
  S                           Point south
  E                           Point east
  W                           Point west

```

## Examples ##
|  | Images |
|--|--------|
| Default | ![Turmites-1](img/Turmites-1.png "Turmites-1") |
| -p LRRL | ![Turmites-2](img/Turmites-2.png "Turmites-2") |
| -p LRRL -i 1e+7 | ![Turmites-3](img/Turmites-3.png "Turmites-3") |
| -p LRRL -e reflect -i 1e+7 | ![Turmites-4](img/Turmites-4.png "Turmites-4") |
