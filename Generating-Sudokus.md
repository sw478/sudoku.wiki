Currently uses a backtracking algorithm to find puzzles.

## process

* creates a random solved board
* saves the board values in the hide struct
* starts with an empty board, populates it one cell at a time, and at each level
checks how many solutions that current board has. Once it finds a board with one solution,
it saves that.

## future

Planning to use unavoidable hitting sets to improve on this