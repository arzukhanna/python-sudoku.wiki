A text file with a grid representing the sudoku puzzle to be solved.

### Grid

A valid grid is one that:

* Contains a total of 81 integers in a 9x9 grid format
* Integers represent a cell and must be in range `0` to `9`
    * `0` - represents an empty cell that needs to be solved
    * `1` to `9` - are cells that have been solved and must not change
* Each row of the grid starts on a new line
* There are no duplicate integers in any row, column or 3x3 cell

#### Example Easy Puzzle

Source: [data/easy.txt](data/easy.txt)

```text
0 2 0 3 5 0 0 8 4
0 0 0 4 6 0 0 5 7
0 0 0 2 0 7 0 1 0
0 0 5 0 4 0 8 0 2
0 6 9 0 2 8 0 0 0
0 0 8 0 0 0 1 0 6
7 3 0 8 0 5 4 2 0
9 0 0 7 3 0 0 6 1
0 5 0 0 9 2 0 0 8
```