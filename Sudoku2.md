Uses dancing links and Algorithm X as well. This program is an experiment on another way to approach sudokus while
still using dancing links and algX.

## second sudoku matrix setup

Instead of each matrix row describing a single placement of a value and its position, each row will
describe the placement of a single value (ex. where all the ones are). No two layouts can overlap in a valid
solved sudoku board, which makes each layout required to be disjoint to each other, making this a
modification of the first matrix setup

    irow: value*layoutNumber (xy*numLayout)
    icol: value associated with layout (xy) and number of cells in a sudoku board (x*y)^2
    
There are only a finite number of possible layouts. For example, this is one of the 3x3 sudoku board layouts:

    .   X   .   |   .   .   .   |   .   .   .
    .   .   .   |   X   .   .   |   .   .   .
    .   .   .   |   .   .   .   |   .   X   .
    _   _   _       _   _   _       _   _   _
    .   .   .   |   .   X   .   |   .   .   .
    .   .   .   |   .   .   .   |   .   .   X
    X   .   .   |   .   .   .   |   .   .   .
    _   _   _       _   _   _       _   _   _
    .   .   X   |   .   .   .   |   .   .   .
    .   .   .   |   .   .   .   |   X   .   .
    .   .   .   |   .   .   X   |   .   .   .
    
Calculating the possible layouts beforehand allows you to not worry about row/col/box constraints during the matrix solve,
resulting in a tradeoff of less matrix columns and less time to find solutions, in exchange for a much higher number of matrix rows.

For example, in a 3x3 board, in each sudoku box, n*m here describes the number of possibilities for where you can place an additional
number of the same value as the rest

    3*3 3*2 3*1
    2*3 2*2 2*1
    1*3 1*2 1*1
    
    num_layouts = (3!^3)*(3!^3)

generalized to:

    num_layouts = (x!^y)*(y!^x)

While it's definitely a large number of layouts, the layouts only need to be calculated once, and you can reuse the set
of layouts for any other sudoku with the same dimensions.

Note that this setup only works faster on (x, y) < (3, 3) compared to the original setup if you compare the number of AlgorithmX() calls.
Right now, anything greater than that will require a massive matrixFile and matrix rows, so this experiment isn't meant for large boards.

## enumeration of layouts

To enumerate layouts, we can label each box row and box column with a set of numbers showing the order in which the X's appear.

First, looking from the top down the columns, moving from left to right, we find which box row contains the Xs in order.

In this box column, moving from left to right, the first X is in box row #1, second in box row #0, third in box row #2. So for
this box column, we get a list = [1, 0, 2] of the box rows.

    .   X   . <-- second
    .   .   .                    box row #0
    .   .   .
    _   _   _
    .   .   .
    .   .   .                    box row #1
    X   .   . <-- first
    _   _   _
    .   .   X <-- third
    .   .   .                    box row #2
    .   .   .

In this example, the list tells us which column inside each box the X will be in. Repeating this process on the other box rows and box
columns allows us to reproduce and encode the layout using only those lists. Therefore, the number of lists needed to encode one layout
is y number of permutation lists length x and x number of permutation lists length y.

To enumerate all possible layouts, you would then just find all possible combinations of the two permutation lists, in which the
count comes out to be x!^y and y!^x.