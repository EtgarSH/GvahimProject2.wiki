There are two files for the arrays:
* ArraysP.asm - Contains the procedures for the arrays.
* ArraysM.asm - Contains the macros for the arrays (This is the file that you need to include in the project).

***

## Macros
### macro NewArray (offset Location, byte Length)
<p>
You can create a new array in a specific offset with this macro. <br />
The array is automatically being cleared (reset to 0) by default.
</p>
Usage: <br />
``` Assembly
DATASEG
    myArrayDS db 5 dup(?)
    myArray equ offset myArrayDS
CODESEG
    include "ArraysM.asm"
.
.
.
.
.
   NewArray myArray, 4
.
.
.
```
* Note: The arrays length is 4, so I saved 1 byte in the dataseg for the counter.
* Highly recommend: In the DATASEG, let your array be much more longer than your length in the macro.

### macro ClearArray (offset Array)
Clears the with zeros.

### macro GetElement (offset Array, byte index) --> al - element
Get an element from the array. <br />
If the index is out of range, the 2 interrupt will be called.

### macro SetElement (offset Array, byte index, byte element)
Set an element in a specific index. <br />
If the index it out of range, the 2 interrupt will be called.

### macro GetLength (offset Array) --> cl - length
Get the length of a specific array.

### macro Sort (offset Array)
Sorts the array with Bubble Sort.

### macro Sum (offset Array) --> al - sum
Calculates the sum of the array.

### macro Average (offset Array) --> ah - Reminder, al - average
Calculates the average of the array.

### macro PrintArray (offset Array)
Prints the array.