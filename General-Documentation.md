## Terminology
### Tape:
The *Tape* is the array of *words* that is the primary form of storage for a Hades program.\
The size of the Tape is 65536 *cells*.\
The *Tape* wraps around, so incrementing the *Pointer* past 65535 will wrap the *Pointer* around to 0.\
Decrementing past 0 will also wrap the *Pointer* around to 65535
### Cell:
A *Cell* is a singular piece of the *Tape*.\
A *cell* holds a single *word*.
### Stack:
The *Stack* is a data structure intended for temporary storage of various pieces of data.\
In the standard library, it is used to hold parameters for *dependencies*.\
The *Stack* can hold 256 *words*.\
If the *Stack* is overloaded, the program will throw an error and stop.
### Element:
An *Element* is a singular *word* on the *Stack*.
### Pointer:
The *Pointer* is the index of the current *cell*.
### Pointer Value:
### Dependency:
### Label:
### Word:
Unsigned 16-bit number

## Pointer Commands
`MOV`:\
...\
`INCP`:\
...\
`DECP`:\
...\
`WTP`:\
...\
`RDP`:\
...

## Pointer Value Commands
`SET`:\
...\
`INCV`:\
...\
`DECV`:\
...\
`WTV`:\
...\
`RDV`:\
...

##