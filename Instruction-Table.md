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
* **System Calls:** `SYSCALL` uses system registers (`S1` - `S4`) for arguments and usually returns results in `R2`.


Here's the table explaining the implemented instructions in your VM, following your specified format:

| Instruction Index | Instruction Name | Description | Argument 1 | Argument 2 | Argument 3 | Argument 4 | Bitwise Results (R3) | Result (R4) |
|-------------------|------------------|-------------|-------------|-------------|-------------|-------------|-----------------------|--------------|
| 1                 | `MOV`           | Moves the value from the source register to the destination register. | Source Register | Destination Register | - | - | - | Source Register Value |
| 2                 | `LIT`           | Loads a literal value into a register. | Destination Register | Literal Value | - | - | - | - |
| 3                 | `ADD`           | Adds the values in two registers. | Operand Register 1 | Operand Register 2 | - | - | - | Operand 1 + Operand 2 | 
| 4                 | `SUB`           | Subtracts the value in register B from register A. | Operand Register 1 | Operand Register 2 | - | - | - | Operand 1 - Operand 2 |
| 5                 | `MUL`           | Multiplies the values in two registers. | Operand Register 1 | Operand Register 2 | - | - | - | Operand 1 * Operand 2 |
| 6                 | `DIV`           | Divides the value in register A by the value in register B. | Operand Register 1 | Operand Register 2 | - | - | - | Operand 1 / Operand 2 |
| 7                 | `MOD`           | Calculates the remainder of the division of register A by register B. | Operand Register 1 | Operand Register 2 | - | - | - | Operand 1 % Operand 2 |
| 8                 | `JMP`           | Jumps execution to the specified instruction address.  | Target Address (as line number) | - | - | - | - | - |
| 9                 | `JZ`            | Jumps to the target address if the value in the test register is zero. | Target Address (as line number) | Test Register | - | - | - | - |
| 10                | `JNZ`           | Jumps to the target address if the value in the test register is not zero. | Target Address (as line number) | Test Register | - | - | - | - |
| 11                | `PUSH`          | Pushes the value from the source register onto the stack. | Source Register | - | - | - | - | - |
| 12                | `POP`           | Pops a value from the stack into the destination register. | Destination Register | - | - | - | - | - |
| 13                | `PEEK`         | Copies the value at the top of the stack into the destination register. | Destination Register | - | - | - | - | - |
| 14                | `STORE`         | Stores the value from the source register into the memory address held in the destination register. | Source Register | Destination Register (holding memory address) | - | - | - | - |
| 15                | `LOAD`          | Loads a value from the specified memory address into the destination register. | Memory Address | Destination Register | - | - | - | - | 
| 16                | `SHL`           | Shifts the bits in the operand register to the left by the amount specified in the shift amount register. | Operand Register | Shift Amount Register | - | - | Operand << Shift Amount | - |
| 17                | `SHR`           | Shifts the bits in the operand register to the right by the amount specified in the shift amount register. | Operand Register | Shift Amount Register | - | - | Operand >> Shift Amount | - | 
| 18                | `AND`           | Performs a bitwise AND on two registers. | Operand Register 1 | Operand Register 2 | - | - | Operand 1 & Operand 2 | - |
| 19                | `OR`            | Performs a bitwise OR on two registers. | Operand Register 1 | Operand Register 2 | - | - | Operand 1 \| Operand 2 | - |
| 20                | `XOR`           | Performs a bitwise XOR on two registers. | Operand Register 1 | Operand Register 2 | - | - | Operand 1 ^ Operand 2 | - |
| 21                | `NOT`           | Performs a bitwise NOT on a register. | Operand Register | - | - | - | ~Operand | - |
| 22                | `PRINTS`        | Prints the value at the top of the stack. | - | - | - | - | - | - |
| 23                | `SYSCALL`       | Executes a system call specified by a number in a system register. | System Call Number Register (S1) | Argument 1 Register (S2) | Argument 2 Register (S3) | Argument 3 Register (S4) | - | System Call Result (usually in R2) |
| 24                | `STR`           | Stores a string literal in memory and puts the starting address in the target register. | Target Register | String Literal | - | - | - | - |
| 25                | `STRLEN`        | Calculates the length of a string and stores it in R4. | Address Register (pointing to the string) | - | - | - | - | String Length |
| 26                | `STRCMP`       | Compares two strings. | String 1 Register (address) | String 2 Register (address) | - | - | - | 0 if equal, 1 if not equal |
| 27                | `STRCAT`       | Concatenates two strings and stores the result in R4 (address). | String 1 Register (address) | String 2 Register (address) | - | - | - | Address of the concatenated string |
| 28                | `STRCPY`       | Copies a string from the source to the destination address. | Source Register (address) | Destination Register (address) | - | - | - | - |
| 29                | `PRINTR`        | Prints the decimal representation of the value stored in the specified register. | Register | - | - | - | - | - |

