If you want to use this program to run your own exact cover problem, here's a list of most things to change.
In main.c, there are different run() functions you can view to get a better idea of what you need to swap out.

## initMatrixFile()

You can do whatever you need to do to write the matrix coordinates to a file (matrixFile) and have d->init
point to that file. In this repo, you can run initMatrixFileSudoku in either C (setup.c)
or in Python (matrixFileCreation.py). You will also need to set rmax and cmax in the dance struct to the
dimensions of the matrix.

## saveSolution()

The list of rows of your solution are stored in d->sols, a list of solTrie leaves. Traversing up a solTrie
leaf till you hit the parent will give you a list of solTries that point to the solution row headers. You
can choose to represent your matrix however you like, but of course you need to be able to encode and decode
the row header numbers of your solutions, so these two functions will go hand in hand.

## hide.c

For sudokus, each given/prefilled cell is a clue, and covering the appropriate rows will constrain the program
to find a single solution. You might have something like this in your custom problem, and creating your own hide.c
function equivalents will allow you to do the same thing. Or if you're trying to do something like generating all
possible solved sudoku boards, you wouldn't necessarily have clues, and won't necessarily have rows to hide. So
you can just comment these functions out in that case.

## secondary columns

For problems like n-queens that require secondary columns, you can declare them as shown in the nqueens function.