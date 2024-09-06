## MVM (Micro Virtual Machine) Wiki

Welcome to the wiki for the MVM (Micro Virtual Machine) project! This wiki provides detailed information about the design, implementation, and usage of MVM. 

### Introduction

MVM is a simple, educational virtual machine written in Kotlin.  It was created to explore the fundamentals of virtual machine architecture and to provide a platform for experimentation.

### Key Features

* **Custom Assembly Language:** MVM uses a straightforward assembly language with instructions for data movement, arithmetic, stack operations, control flow, memory access, and system calls.
* **Fixed Memory:** MVM uses a fixed amount of memory, simplifying memory management.
* **Error Handling:** The VM utilizes exceptions for robust error handling. 

### Architecture

* **Registers:**  MVM uses a set of registers, including general-purpose registers, system call registers, and return registers.
* **Memory:** The VM has a fixed amount of memory that is universally accessible.
* **Instruction Decoder:** The VM includes a component to decode bytecode instructions.
* **Execution Engine:** The execution engine fetches, decodes, and executes instructions.
* **System Calls:** MVM provides a limited set of system calls to interact with the underlying operating system.

### Using MVM

1. **Writing Byte Code:**  Programs are written in the MVM assembly language.
3. **Bytecode Execution:** The MVM loads and executes the bytecode, interacting with the memory, registers, and system calls.

### Wiki Sections:

* **[Getting Started](getting_started_page):** A guide for setting up and running the MVM.(TODO. never/one day)
* **[Explaining The Architecture](explaining_the_architecture_page):** A explanation to how the VM works under the hood
* **[Bytecode Format](bytecode_format_page):**  A description of the bytecode format used by the VM. 
* **[System Calls](system_calls_page):** A list and explanation of the system calls supported by the VM.
* **[Instruction](instructions_page):**A list of all the instructions supported by the VM**
* **[Error Handling](error_handling_page):**  Information on how MVM handles errors and exceptions.

### Contributing

Contributions to the MVM project are welcome!  Feel free to submit issues or pull requests on GitHub. 





