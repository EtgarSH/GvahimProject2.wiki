There are two files for the arrays:
* MatrixP.asm - Contains the procedures for the matrix.
* MatrixM.asm - Contains the macros for the matrix.

***

## Macros
### NewMatrix (offset Location, byte rows, byte columns)
<p>
Usage: <br />
</p>
``` Assembly
DATASEG
    myMatrixDS db 100 dup(?) ; Allocate memory for your matrix
    myMatrix equ offset myMatrixDS ; Equate myMatrix to the offset of myMatrixDS (Before Assembler)
CODESEG
    include "ArraysM.asm"
.
.
.
.
.
    NewMatrix myMatrix, 6, 4 ; Reset matrix system for your new matrix using the matrix field of memory
.
.
.
```
***

### macro GetRows (offset Matrix) -> ah
<p>
Returns the rows length in ah
</p>

***

### macro GetColumns (offset Matrix) -> al
<p>
Returns the columns length in al
</p>

***

### macro GetNode (offset Matrix, byte i, byte j) -> al
<p>
Get a node from a matrix and sign it in al.
</p>
``` Assembly
DATASEG
    myMatrixDS db 100 dup(?) ; Allocate memory for your matrix
    myMatrix equ offset myMatrixDS ; Equate myMatrix to the offset of myMatrixDS (Before Assembler)
CODESEG
    include "ArraysM.asm"
.
.
.
.
.
    NewMatrix myMatrix, 6, 4 ; Reset matrix system for your new matrix using the matrix field of memory
    GetNode myMatrix, 2, 1
    add al, 30h ; convert digit to ascii
    Write al ; print the digit (read: Console Assembly Files (x86))
.
.
.
```
***

### macro SetNode (offset Matrix, byte i, byte j, byte element)
<p>
Set a node in a matrix.
</p>

``` Assembly
DATASEG
    myMatrixDS db 100 dup(?) ; Allocate memory for your matrix
    myMatrix equ offset myMatrixDS ; Equate myMatrix to the offset of myMatrixDS (Before Assembler)
CODESEG
    include "ArraysM.asm"
.
.
.
.
.
    NewMatrix myMatrix, 6, 4 ; Reset matrix system for your new matrix using the matrix field of memory
    SetNode myMatrix, 2, 1, 7 ; setting the node myMatrix[i, j] to be 7
    GetNode myMatrix, 2, 1
    add al, 30h
    Write al ; should print 7
.
.
.
```

***

### macro SumRow (offset matrix, byte i) -> al
<p>
Calculates the sum of a specific row.
</p>

***

### macro GetRow (offset matrix, byte i) -> si
<p>
   calculates the offset of a specific row (as an Array.asm array).
</p>