The n queens problem can be reduced to an exact cover problem, meaning this program can solve it.

## definition

The n queens problem is finding the possible layouts of n number of queens on an n*n chess
board in a way that no two queens can "attack" each other, meaning no two queens are on the same
rank (row), file (column), or diagonal.

## as an exact cover problem

To translate this to an exact cover problem, we can see that the constraint is that no two queens can be on
the same rank, file, or diagonal. A direct parallel to the exact cover problem is that no two X's can be
on the same column. So in our exact cover problem, the matrix rows refer to each position on the n*n board,
and the matrix columns the X's are on refer to which rank, file, and column the position is on.

## secondary columns

While it's clear that there must be at least one queen on each rank and file, that's not true for the diagonals.
For this reason, the matrix columns that refer to the diagonals are considered "secondary", meaning the matrix
can be considered solved even if there isn't an X on a secondary column.

## distribution of queens on board

There is a bonus feature in the program that shows the distribution of all solution queens overlaid on a single board.
It shows that you're more likely to find a queen on the edge of a board than in the center or corners of a solution board.
