# Instruction Table
Yes I know its hard to read

**Notes**

* **Argument Types:**
    - "Register" indicates a general-purpose, system, or return register.
    - "Instruction Address" should be a line number in the assembly code.
    - "Memory Address" should be a valid decimal memory address.
    - "String Literal" should be enclosed in double quotes.
* **Result (R4):**  Most arithmetic and comparison instructions store their result in the `R4` (return value) register.
* **Bitwise Result (R3):**  Bitwise instructions store their result in the `R3` register.
* **System Calls:** For a list of available system calls and their arguments, refer to the [System Call Documentation]TODO WILL GET THERE



| Instruction Index | Instruction Name | Description | Argument 1 | Argument 2 | Argument 3 | Argument 4 | Result (R4) | Bitwise Result (R3) |
|---|---|---|---|---|---|---|---|---|
| 1 | `ADD`  | Adds the values in Arg1 and Arg2. | Register  | Register  | -          | -          |  Sum of Arg1 and Arg2 | - |
| 2 | `SUB`  | Subtracts Arg2 from Arg1.     | Register  | Register  | -          | -          |  Arg1 - Arg2  | - |
| 3 | `MUL`  | Multiplies Arg1 by Arg2.       | Register  | Register  | -          | -          | Arg1 * Arg2  | - |
| 4 | `DIV`  | Divides Arg1 by Arg2.         | Register  | Register  | -          | -          | Arg1 / Arg2  | - |
| 5 | `MOD`  | Computes Arg1 modulo Arg2.      | Register  | Register  | -          | -          | Arg1 % Arg2  | - |
| 6 | `EQ`   | Checks if Arg1 equals Arg2.    | Register  | Register  | -          | -          | 0 if equal, 1 otherwise  | - | 
| 7 | `LIT`  | Loads a literal value into a register. | Register  | Literal Value | -          | -          | - | - | 
| 8 | `MOV`  | Moves the value from Arg1 to Arg2. | Register | Register | -          | -          | - | - |
| 9 | `JMP`  | Jumps to the specified instruction address. | Instruction Address | -          | -          | -          | - | - |
| 10 | `JZ`   | Jumps to the address if the value in Arg2 is zero. | Instruction Address | Register | -          | -          | - | - |
| 11 | `JNZ`  | Jumps to the address if Arg2 is not zero. | Instruction Address | Register | -          | -          | - | - |
| 12 | `PUSH` | Pushes the value in Arg1 onto the stack. | Register  | -          | -          | -          | - | - |
| 13 | `POP`  | Pops a value from the stack into Arg1. | Register  | -          | -          | -          | - | - | 
| 14 | `PEEK` | Copies the top value of the stack into Arg1 (without popping). | Register | -          | -          | -          | - | - |
| 15 | `LOAD` | Loads a value from memory into Arg2. | Memory Address | Register | -          | -          | - | - |
| 16 | `STORE` | Stores the value in Arg1 into memory. | Register | Memory Address | -          | -          | - | - |
| 17 | `AND`  | Performs bitwise AND.         | Register  | Register  | -          | -          | - | Arg1 & Arg2 |
| 18 | `OR`   | Performs bitwise OR.          | Register  | Register  | -          | -          | - | Arg1 \| Arg2 |
| 19 | `XOR`  | Performs bitwise XOR.         | Register  | Register  | -          | -          | - | Arg1 ^ Arg2 |
| 20 | `NOT`  | Performs bitwise NOT.         | Register  | -          | -          | -          | - | ~Arg1 |
| 21 | `SHL`  | Performs bitwise left shift.  | Register  | Register (Shift Amount) | -          | -          | - | Arg1 << Arg2 |
| 22 | `SHR`  | Performs bitwise right shift. | Register  | Register (Shift Amount) | -          | -          | - | Arg1 >> Arg2 |
| 23 | `PRINTS` | Prints the value on top of the stack. | -          | -          | -          | -          | - | - | 
| 24 | `SYSCALL` | Executes a system call.   | System Register (Call ID) | System Register (Arg1)  | System Register (Arg2) | System Register (Arg3) | Result of Syscall (This is stored IN `R2`!!!!!) | - |
| 25 | `STR` | Writes string literal to memory. | Register | String Literal | -          | -          | Memory Address of string start | - |
| 26 | `STRLEN` |  Calculates the length of the string. | Register (String Address) | - | - | - | Length of String | - |
| 27 | `STRCPY` | Copies a string from one memory location to another. | Register (Source) | Register (Destination) | - | - | - | - |
| 28 | `STRCMP` | Compares two strings. | Register (String 1) | Register (String 2) | - | - | 0 if equal, 1 otherwise | - | 
| 29 | `STRCAT` | Concatenates two strings. | Register (String 1) | Register (String 2) | - | - | Memory Address of concatenated string | - | 

