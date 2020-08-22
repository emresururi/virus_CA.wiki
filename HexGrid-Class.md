This class provides basic layout for 2D hexagonal (armchair) grids. It supports various kinds of indexing and 1:1 maps the grid to a storage matrix.

# Usage
`from HexGrid import *`

`grid = HexGrid(nx, ny, origin="tl", center_origin=())`

Here, `nx` and `ny` designate the dimensions of the grid with `nx` determining the width and `ny` the height. `origin` and `center_origin` parameters are related to the preferred indexing system and origin location (where applicable).

# Indexing systems
There are 3 approaches for the indexing, set by the `origin` parameter:
* `tl` : Top-left, where the origin is placed in the top-left cell, and the indexing is accounted by (i,j) where `i` stores the row and `j` stores the column via the basis vectors being along South and Northeast directions. In this sense, for example, the cell towards the SE of the origin cell is indexed as (1,1).
* `bl` : Bottom-left indexing with the cells being indicated by (x,y). In this indexing, the grid can be thought of the 1st quadrant of a typical 'Cartesian' axis system, with the reference cell being located at the origin. `x` counts the columns (rightwards) from the origin, while `y` indicates the rows (upwards) from the bottom of that column. As an example, the cell that is twice NE of the origin cell is indexed as (2,1).
* `center` : Center is designated by the user and the indexing system is that of 'bl'. If the optional `center_origin` parameter (accepts two elements list/tuple (i,j)) is given, then, that specific cell (in terms of the `tl`'s (i,j) notation) will be set as the origin cell. If it is omitted, then, roughly, the center cell of the grid will be designated as the origin cell. For example, if (3,2) is given as the center_origin, then the cell corresponding to (3,2) in the `tl` notation or conversely, (2,3) in the `bl` approach will be set as the (0,0) for this indexing system. The cell SE to this origin cell will be (1,-1) in this system ((4,3) in the `tl` system; (3,2) in the `bl` system)

## The (q,r) row/column system
