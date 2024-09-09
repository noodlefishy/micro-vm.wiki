## Register Types in MVM

This document describes the different types of registers used in the MVM (Micro Virtual Machine) architecture and their purposes.

### Overview

Registers are small, high-speed memory locations within the VM that hold data values during program execution. MVM utilizes three types of registers:

* **General-Purpose Registers:** Used for general computations and data manipulation.
* **System Call Registers:** Dedicated to handling system calls(Although can be used just like `general-purpose registers`). 
* **Return Registers:**  Used to store the results of operations and system calls.

### General-Purpose Registers

* **Mnemonic Prefix:**  `G`
* **Registers:** `G1`, `G2`, `G3`, `G4`
* **Purpose:**  These registers are used for most arithmetic, logical, and data movement operations. They can store intermediate values, operands for instructions, and results of calculations.

**Example Usage:**

```assembly 
// Load a literal value (10) into register G1
LIT G1 10

// Add the values in G1 and G2, store the result register(R4). Loading into R4 always happens
ADD G1 G2
```

### System Call Registers

* **Mnemonic Prefix:** `S`
* **Registers:** `S1`, `S2`, `S3`, `S4`
* **Purpose:**  These registers are specifically used for system calls. When running a syscall. The MVM always looks here for what to do.   
    * `S1` holds the system call number (which identifies the system call to execute).
    * `S2`, `S3`, and `S4` are used to pass arguments to the system call. 

**Example Usage:**

```assembly
// System call to write "Hello" to the standard output.

LIT S1 25  // Loads 25(write to the screen syscall) into S1
STR G1 "Hello, World!" // Stores the string into memory. And the starting address into G1
MOV S2 G1 // Moves the starting address from G1 into S2
SYSCALL

// output
// Hello, World!
// There is no newline character
```

### Return Registers

* **Mnemonic Prefix:** `R`
* **Registers:** `R1`, `R2`, `R3`, `R4`
* **Purpose:** These registers are used to store the results of operations, including the results of system calls. Note these are automaticly stored by most instructions and system calls and usually are forced to be returned into these registers 

**Example Usage:**

```assembly
// Perform an addition and use the result in R4

LIT G1 10 // Loads the literal '10' into G1
LIT G2 5  // Loads the literal '5' into G1
ADD G1 G2 // Adds the value in 'G1' & 'G2' and returns it into 'R4'
PUSH R4   // Pushes the value of `R4` onto the stack
PRINTS    // Prints the value on the stack 
```

### Key Points

* **Register Size:** All registers in MVM currently hold 32-bit integer values.
* **Dedicated Use:**  Each register type has a specific purpose. System call registers are not used for general computations, and return registers are primarily for storing results (but they all technically can be).   
* **Limited Number:**  The limited number of registers encourages efficient use of registers and optimization strategies (e.g., using the stack for temporary storage).