## System Calls in MVM

This document provides a detailed description of the system calls supported by the Micro Virtual Machine (MVM).  System calls are a mechanism for guest programs running within MVM to request services from the underlying operating system or the MVM environment itself. 

### Overview

System calls allow programs in MVM to perform actions that require access to resources managed by the host operating system, such as:

* **File I/O:** Opening, reading, writing, and closing files.
* **Process Management:** Creating new processes, terminating processes, and waiting for child processes.
* **Time:** Getting the current system time.
* **Input/Output:** Writing output to the console.

### System Call Mechanism

* **`SYSCALL` Instruction:**  MVM uses the `SYSCALL` instruction to initiate a system call.
* **System Call Number:**  The `SYSCALL` instruction requires a system call number as its first operand.  This number identifies which system call to execute.
* **Arguments:**  System calls may require additional arguments, which are passed in designated system call registers (`S2`, `S3`, and `S4`).
* **Result:** The result of a system call (if any) is typically returned in register `R2`.

### System Call Table
Heres a file with just the syscalls -> [Syscalls table](System-Calls-Table)

| System Call Number | Name          | Description                                                                                                              | Arguments (Registers)                  | Result (R2)                           |
|---------------------|----------------|----------------------------------------------------------------------------------------------------------------------|----------------------------------------|---------------------------------------|
| 1                   | `readFile`     | Reads data from a file into a buffer.                                                                              | `fd` (S2), `buffer` (S3), `count` (S4) | `Number of bytes read`                |
| 2                   | `writeFile`    | Writes data from a buffer to a file.                                                                               | `fd` (S2), `buffer` (S3), `count` (S4) | `Number of bytes written`             |
| 3                   | `open`         | Opens a file with the specified path, flags, and mode.                                                               | `path` (S2), `flags` (S3), `mode` (S4)  | `File descriptor`                     |
| 4                   | `close`        | Closes a file.                                                                                                        | `fd` (S2)                             |                                       |
| 5                   | `fork`         | Creates a new process that is a copy of the current process.                                                           |                                        | `Process ID of the child process`     |
| 6                   | `exit`         | Terminates the current process with the specified exit status.                                                           | `status` (S2)                         |                                       |
| 7                   | `wait`         | Waits for a child process to terminate and retrieves its exit status.                                                    | `pid` (S2), `status` (S3)             | `Exit status of the child process`    |
| 8                   | `readSock`     | Reads data from a socket into a buffer.                                                                             | `fd` (S2), `buffer` (S3), `count` (S4) | `Number of bytes read`                |
| 9                   | `writeSock`    | Writes data from a buffer to a socket.                                                                              | `fd` (S2), `buffer` (S3), `count` (S4) | `Number of bytes written`             |
| 10                  | `socket`       | Creates a new socket with the specified address family, type, and protocol.                                             | `domain` (S2), `type` (S3), `protocol` (S4) | `Socket descriptor`                   |
| 11                  | `bind`         | Binds a socket to a specific network address.                                                                          | `fd` (S2), `address` (S3)               |                                       |
| 12                  | `listen`       | Puts a socket into listening mode.                                                                                    | `fd` (S2), `backlog` (S3)              |                                       |
| 13                  | `accept`       | Accepts a connection request on a listening socket.                                                                   | `fd` (S2)                             | `Socket descriptor of the connection` |
| 14                  | `connect`      | Establishes a connection to a socket.                                                                                 | `fd` (S2), `address` (S3)               |                                       |
| 15                  | `getTimeOfDay` | Gets the current system time.                                                                                        |                                        | `System time`                         |
| 16                  | `execve`       | Replaces the current process with a new program.                                                                     | `path` (S2), `argv` (S3), `envp` (S4)   |                                       |
| 17                  | `getpid`       | Retrieves the process ID of the current process.                                                                       |                                        | `Process ID`                          |
| 18                  | `getuid`       | Retrieves the user ID of the current process.                                                                        |                                        | `User ID`                             |
| 19                  | `getcwd`       | Retrieves the current working directory.                                                                              |                                        | `Current working directory`           |
| 20                  | `chdir`        | Changes the current working directory.                                                                               | `path` (S2)                           |                                       |
| 21                  | `mkdir`        | Creates a directory.                                                                                                 | `path` (S2)                           |                                       |
| 22                  | `rmdir`        | Removes a directory.                                                                                                 | `path` (S2)                           |                                       |
| 23                  | `create`       | Creates a file.                                                                                                   | `path` (S2)                           | `File descriptor`                     |
| 24                  | `remove`       | Removes a file.                                                                                                   | `path` (S2)                           |                                       |
| 25                  | `writeIo`      | Writes a string to the screen starting at `address` in memory and incrementing and printing the ASCII                 | `address` (S2), `len` (S3)              |                                       |

###  Error Handling

System calls might encounter errors (e.g., file not found, permission denied, network errors). The behavior of system calls in error cases will depend on your specific implementation.  Here are some common approaches:

* **Return Value:**  Many system calls return a negative value to indicate an error. The `errno` variable (if implemented in your VM) can provide more specific error information.
* **Exceptions:** You can throw a `SystemCallException` (or a more specific exception type) to indicate a system call error.

### Example

```assembly
// Open a file named "myfile.txt" for reading
LIT S1 3        // System call number for 'open'
LIT S2 500      // Address of the string "myfile.txt" in memory
LIT S3 0         // Flags (read-only)
LIT S4 0         // Mode (not used for opening)
SYSCALL          // Execute the system call
MOV R2 G1       // Store the file descriptor in G1 (assuming the call was successful) 

// ... (Use the file descriptor in G1 to read from the file) ...
```

###  Additional Notes:

* **Operating System Dependencies:**  The implementation of system calls might depend on the underlying operating system where your VM is running.
* **Security:**  Carefully consider security implications when implementing system calls, especially those related to file system access and process management.

This "System Calls" document provides a comprehensive overview of how guest programs in MVM can interact with external resources and the VM environment through system calls. 






