# Instruction Set

This page provides a detailed reference for the MVM (Micro Virtual Machine) byte-code instruction set. The VM directly
executes the instructions listed here.

## Overview

MVM employs a simple, human-readable assembly language. Each instruction is represented by a mnemonic (a short,
descriptive word), followed by zero or more arguments. Instructions are generally executed sequentially, unless a
control flow instruction alters the execution order.

### Instruction Format

```
<instruction_name> <argument_1> <argument_2> ...
```

**Example:**

```assembly
MOV G1 R4      // Move the value in register G1 to register R4
ADD G1 G2      // Add the values in G1 and G2, store the result in R4
               // (Most results are automatically stored in R4, We will take more about this later)
JMP 10         // Jump to line 10 in the code
```

## Instruction Categories

To make it easier to understand and navigate, we group the instructions into categories based on their functionality.

### Data Transfer Instructions

| Instruction | Description                                                               | Argument 1           | Argument 2              |
|-------------|---------------------------------------------------------------------------|----------------------|-------------------------|
| MOV         | Moves a value from one register (`argument 1`) to another (`argument 2`). | `source: Register`   | `destination: Register` |
| LIT         | Loads a literal (a 32-bit integer) into a register (`argument 1`).        | `register: Register` | `literal: Int`          |

### Arithmetic Instructions

| Instruction | Description                                                                                            | Arguments                                    |
|-------------|--------------------------------------------------------------------------------------------------------|----------------------------------------------|
| `ADD`       | Adds the values in the two argument registers and stores the result in R4.                             | `Argument 1 Register`, `Argument 2 Register` |
| `SUB`       | Subtracts the value in the second argument register from the first and stores the result in R4.        | `Argument 1 Register`, `Argument 2 Register` |
| `MUL`       | Multiplies the values in the two argument registers and stores the result in R4.                       | `Argument 1 Register`, `Argument 2 Register` |
| `DIV`       | Divides the value in the first argument register by the second and stores the result (quotient) in R4. | `Argument 1 Register`, `Argument 2 Register` |
| `MOD`       | Calculates the remainder (modulus) of the division and stores the result in R4.                        | `Argument 1 Register`, `Argument 2 Register` |
| `EQ`        | Checks if the values in two registers are equal. Sets R4 to 0 if equal, 1 if not.                      | `Argument 1 Register`, `Argument 2 Register` |

### Stack Operations

| Instruction | Description                                                            | Arguments              |
|-------------|------------------------------------------------------------------------|------------------------|
| `PUSH`      | Pushes a value from a register onto the stack.                         | `Source Register`      |
| `POP`       | Pops a value from the stack and stores it in the destination register. | `Destination Register` |
| `PEEK`      | Copies the value at the top of the stack to the destination register.  | `Destination Register` |

### Control Flow Instructions

| Instruction | Description                                                                       | Arguments                                         |
|-------------|-----------------------------------------------------------------------------------|---------------------------------------------------|
| `JMP`       | Unconditionally jumps to the specified line number in the program.                | `Target Instruction Line Number` , `N/A`          |
| `JZ`        | Jumps to the specified line number if the value in the test register is zero.     | `Target Instruction Line Number`, `Test Register` |
| `JNZ`       | Jumps to the specified line number if the value in the test register is not zero. | `Target Instruction Line Number`, `Test Register` |

### Memory Access Instructions

| Instruction | Description                                                                    | Arguments                                | 
|-------------|--------------------------------------------------------------------------------|------------------------------------------|
| `LOAD`      | Loads a value from the specified memory address into the destination register. | `Memory Address`, `Destination Register` |
| `STORE`     | Stores the value from the source register into the specified memory address.   | `Source Register`, `Memory Address`      |

### Bitwise Instructions

| Instruction | Description                                                                                                 | Arguments                                    |
|-------------|-------------------------------------------------------------------------------------------------------------|----------------------------------------------|
| `AND`       | Performs a bitwise AND operation on the values in two registers and stores the result in  R4.               | `Argument 1 Register`, `Argument 2 Register` |
| `OR`        | Performs a bitwise OR operation on the values in two registers and stores the result in  R4.                | `Argument 1 Register`, `Argument 2 Register` |
| `XOR`       | Performs a bitwise XOR operation on the values in two registers and stores the result in  R4.               | `Argument 1 Register`, `Argument 2 Register` |
| `NOT`       | Performs a bitwise NOT operation on the value in the Argument register and stores the result in  R4.        | `Argument Register`, `N/A`                   |
| `SHL`       | Shifts the bits in the Argument register to the left by the specified amount and stores the result in  R4.  | `Argument Register`, `Shift Amount`          |
| `SHR`       | Shifts the bits in the Argument register to the right by the specified amount and stores the result in  R4. | `Argument Register`, `Shift Amount`          |

### System Calls

| Instruction | Description                                                                                                | Arguments                                                                          |
|-------------|------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------|
| `SYSCALL`   | Executes the system call specified by the system call number in S1, using the arguments in S2, S3, and S4. | `System Call Number (S1)`, `Argument 1 (S2)`, `Argument 2 (S3)`, `Argument 3 (S4)` |

### I/O Instructions

| Instruction | Description                                             | Arguments            |
|-------------|---------------------------------------------------------|----------------------|
| `PRINTS`    | Print the value at the top of the stack to the console. | `N/A`                |  
| `PRINTR`    | Print the value in a specified register                 | `specified register` | 

## Argument Types

* **Registers:** The MVM uses the following register types:
    * `G1`-`G4`:  General-purpose registers (used for data manipulation).
    * `S1`-`S4`: System call registers (used for system call arguments).
    * `R1`-`R4`: Return registers (used for storing results of operations and system calls).
* **Memory Addresses:** Memory addresses are represented as decimal integers.
* **Literal Values:** Literal values are also represented as decimal integers.
* **Strings:** These are ASCII strings that can be loaded into memory. They are represented in double quotes like this
  `"Hello, World!!!"`

## Additional Notes

* **Line Numbering:** Line numbers are implicit and start at 1.
* **Case Sensitivity:** Instructions and register names are not case-sensitive (e.g., `MOV`, `mov`, and `Mov` are not
  equivalent).
* **Comments:** Are allowed after an instruction or use // to write comments on a new line.
  Comment syntax

```assembly
THINGS // This comment is valid
THINGS    If thats all the arguments this is valid too
// So is this comment
 
```

## Examples

### Data Transfer Examples

* **Load a value into G1:**

  ```assembly
  LIT G1 10 // Load the value 10 into register G1
  ```

* **Move a value from R4 to G3:**

  ```assembly
  MOV G3 R4 // Move the value currently in R4 to G3
  ```

### Arithmetic examples

* **Add two values:**

  ```assembly
  LIT G1 10 // Load 10 into G1
  LIT G2 5  // Load 5 into G2
  ADD G1 G2 // Add G1 and G2 (result stored in R4)
  ```

* **Subtract two values:**

  ```assembly
  LIT G1 15 // Load 15 into G1
  LIT G2 7  // Load 7 into G2
  SUB G1 G2 // Subtract G2 from G1 (result stored in R4)
  ```

* **Multiply two values:**

  ```assembly
  LIT G1 4 // Load 4 into G1
  LIT G2 6  // Load 6 into G2
  MUL G1 G2 // Multiply G1 and G2 (result stored in R4)
  ```

* **Divide two values:**

  ```assembly
  LIT G1 20 // Load 20 into G1
  LIT G2 4  // Load 4 into G2
  DIV G1 G2 // Divide G1 by G2 (result stored in R4)
  ```

* **Calculate the modulus:**

  ```assembly
  LIT G1 17 // Load 17 into G1
  LIT G2 5  // Load 5 into G2
  MOD G1 G2 // Calculate the remainder of 17 divided by 5 (result stored in R4)
  ```

* **Check for equality:**

  ```assembly
  LIT G1 10 // Load 10 into G1
  LIT G2 10 // Load 10 into G2
  EQ G1 G2 // Check if G1 and G2 are equal (R4 will be 0 if true, 1 if false)
  ```

### Stack Operations Examples

* **Push a value onto the stack:**

  ```assembly
  LIT G1 5 // Load 5 into G1
  PUSH G1 // Push the value in G1 onto the stack
  ```

* **Pop a value from the stack:**

  ```assembly
  POP G2 // Pop the top value from the stack and store it in G2
  ```

* **Peek at the top of the stack:**

  ```assembly
  PEEK G3 // Copy the value at the top of the stack to G3 without removing it
  ```

### Control Flow Examples

* **Jump to line 15:**

  ```assembly
  JMP 15 // Unconditionally jump to line 15 
  ```

* **Jump to line 8 if R4 is zero:**

  ```assembly
  JZ 8 R4 // Jump to line 8 if the value in R4 is zero
  ```

* **Jump to line 20 if R1 is not zero:**

  ```assembly
  JNZ 20 R1 // Jump to line 20 if the value in R1 is not zero
  ```

### Memory Access Instructions Examples

* **Load a value from memory address 1000 into G1:**

  ```assembly
  LOAD 1000 G1 // Load the value at memory address 1000 into G1
  ```

* **Store the value in G2 into memory address 2000:**

  ```assembly
  STORE G2 2000 // Store the value in G2 at memory address 2000
  ```

### Bitwise Examples

* **Perform a bitwise AND operation:**

  ```assembly
  LIT G1 0b1100 // Load 12 (binary 1100) into G1
  LIT G2 0b0110 // Load 6 (binary 0110) into G2
  AND G1 G2 // Perform bitwise AND (result stored in R4)
  ```

* **Perform a bitwise OR operation:**

  ```assembly
  LIT G1 0b1010 // Load 10 (binary 1010) into G1
  LIT G2 0b0101 // Load 5 (binary 0101) into G2
  OR G1 G2 // Perform bitwise OR (result stored in R4)
  ```

* **Perform a bitwise XOR operation:**

  ```assembly
  LIT G1 0b1011 // Load 11 (binary 1011) into G1
  LIT G2 0b0110 // Load 6 (binary 0110) into G2
  XOR G1 G2 // Perform bitwise XOR (result stored in R4)
  ```

* **Perform a bitwise NOT operation:**

  ```assembly
  LIT G1 0b1010 // Load 10 (binary 1010) into G1
  NOT G1 // Perform bitwise NOT (result stored in R4)
  ```

* **Shift bits to the left:**

  ```assembly
  LIT G1 0b1010 // Load 10 (binary 1010) into G1
  LIT G2 2 // Load 2 into G2
  SHL G1 G2 // Shift the bits in G1 left by 2 places (result stored in R4)
  ```

* **Shift bits to the right:**

  ```assembly
  LIT G1 0b1010 // Load 10 (binary 1010) into G1
  LIT G2 1 // Load 1 into G2
  SHR G1 G2 // Shift the bits in G1 right by 1 place (result stored in R4)
  ```

### I/O Examples

* **Print the value at the top of the stack:**

  ```assembly
  LIT G1 123 // Load 123 into G1
  PUSH G1 // Push the value in G1 onto the stack
  PRINTS // Print the value at the top of the stack
  ```

* **Print the value in G2:**

  ```assembly
  LIT G2 42 // Load 42 into G2
  PRINTR G2 // Print the value in G2
  ```
