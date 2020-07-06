# Python Notes
## Intro:

### Operations:
Can do basic math (7 +5), (12 / 3)

The # is like // in C, # nullifies all text in line, used for commenting

Exponentiation: ** Ex. (4**3) yields 64

Modulo: % A type of division that yields the remainder. Ex. (21%4) yields 1

import math - allows for a wide variety of operations to be used, trig functions for example

### Variables:
Semicolons are gone?!

Integers are still int

Variables with decimals are still floats

String is a way to represent text, uses “ “ or ‘ ‘, represented by str

Booleans can be true or false, represented by bool

To find the type of variable, say type(variable)

To convert an int to a string, say str(variable)

Can convert most any to any type of variable

Adding + "," + to a string is called concatenation, and it allows you to still reference variable values while adding text to the string

variable[0:10] - slicing allows you to cut off characters in strings


### Conditionals:
Most if else statements are similar or the same

Instead of else if, it is elif

Use a colon after condition Ex. if(x=1):

while 1: - think of this as the joystick while loop in VEX

while True: - another form of a while loop

### New Conditionals:
with

as

not

or

and

### Exception Handling:
try:

except:

Think of this as a complex if, else statement that can try some thing and find an error. These commands are very powerful, they can be the basis of the program, it is more than a try, it is a do if you can. Whatever is within the try will be executed, and only if errors arise will the except be referenced.

### Useful Terms and Statements
import xAny - imports a library of files and commands

print() - prints anything to the screen

type() - will yield the type of a variable

break - breaks out of a while loop

continue - disregards rest of while loop and returns to top

return - used in threads to terminate the thread and return to the main

quit() - one way to end a program, good for except statements

exit() - another way to end a program, good for except statements

split.xString(", ",5) - will split up a string at a determined number of intervals, in this case 5, at each indicating point, if you make a list before split.xString, you can assign the pieces to variable names

format(x, '.5f') - cuts off a decimal at a determined number of places, in this case 5

round(x, 5) - rounds a decimal to a determined number of places, in this case 5

"\r\n" - carriage return, new line This can be added to strings to signify the end of a line. The backslash causes itself and the character after it to be read as one character instead of two.

len() - returns the length of a variable, string, or list, which can be manipulated, for example you could drop the last few digits
