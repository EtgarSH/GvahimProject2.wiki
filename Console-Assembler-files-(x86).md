Console asm has been written because of the need for methods for the Console interface.

## General
* ConsoleP.asm - The Console Procedures.
* ConsoleM.asm - The Console Macros - for better interface for the programmer.

## Macros

### macro Write (byte Char)
Prints char (ASCII)
*Usage:
`Write 'P'`

***

### macro WriteSeq (offset Location)
Prints the string in ds:Location -> '$'.

***

### macro WriteLine (offset Location)
Prints the string in ds:Location -> '$' with a new line after.

***

### macro ReadLine (offset Buffer)
Read the line from the user input and writes it into the Buffer.

***

### macro ReadKey --> byte al (ASCII)
Read a key from the user input and writes it into al (without printing the ASCII character).

***

### macro EnterVGAMode
Enters VGA mode with the ability to screen colors.

***

### macro SetBackgroundColor (byte Color)
Change the background of the console.
For more information and colors: <http://microvga.com/images/uvga_colors.jpg/>