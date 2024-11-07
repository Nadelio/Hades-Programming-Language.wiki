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
The *Pointer Value* is the *word* stored outside of the *Tape* and *Stack*.
### Dependency:
A *Dependency* is the Hades equivalent to a function in most other languages.\
*Dependencies* interact with the same *Tape* and *Stack* as the main program.\
*Dependencies* do not have different *Pointers* or *Pointer Values*.\
*Dependencies* also inherit all of the *labels* and *dependencies* of the main program.\
### Label:
A *Label* is a named index of the *Tape* that can be jumped to.
### Word:
Unsigned 16-bit number

## Pointer Commands
### `MOV [X]`:
Move the Pointer to the given index.
```nasm
MOV [10] ; move pointer to index 10 ;
```
```mermaid
flowchart LR
 A[Index: 0] --MOV [10]--- B[Index: 10]
```
### `INCP`:
Move the Pointer *right* once.
```nasm
INCP ; ptr++ ;
```
```mermaid
flowchart LR
 A[Index: 0] --INCP--- B[Index: 1]
```
### `DECP`:
Move the pointer *left* once.
```nasm
DECP ; ptr-- ;
```
```mermaid
flowchart LR
 A[Index: 1] --DECP--- B[Index: 0]
```
### `WTP`:
Write the Pointer's position to RAM
```nasm
WTP ; RAM[ptr] = ptr ;
```
```mermaid
flowchart LR
  A[Pointer Position] --WTP--- B["RAM[Pointer Position]"]
```
### `RDP`:
Read the Pointer's position to the Pointer Value
```nasm
RDP ; ptrVal = ptr ;
```
```mermaid
flowchart LR
 A[Pointer Position] --RDP--- B[Pointer Value]
```

## Pointer Value Commands
### `SET [X]`:
Set the Pointer Value to the given number
```nasm
SET [10] ; ptrVal = 10 ;
```
```mermaid
flowchart LR
 A[Pointer Value: 0] --SET [10]--- B[Pointer Value: 10]
```
### `INCV`:
Increment the Pointer Value once
```nasm
INCV ; ptrVal++ ;
```
```mermaid
flowchart LR
 A[Pointer Value: 0] --INCV--- B[Pointer Value: 1]
```
### `DECV`:
Decrement the Pointer Value once
```nasm
DECV ; ptrVal-- ;
```
```mermaid
flowchart RL
 A[Pointer Value: 1] --DECV--- B[Pointer Value: 0]
```
### `WTV`:
Write the Pointer Value to RAM
```nasm
WTV ; RAM[ptr] = ptrVale ;
```
```mermaid
flowchart LR
  A[Pointer Value] --WTV--- B["RAM[Pointer Position]"]
```
### `RDV`:
Read from RAM into the Pointer Value
```nasm
RDP ; ptrVal = RAM[ptr] ;
```
```mermaid
flowchart LR
 A["RAM[Pointer Position]"] --RDP--- B[Pointer Value]
```

## TBD