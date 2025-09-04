\# Customizable Virtual File System (CVFS) in C++



This project is a simulation of a file system implemented in C++. It provides a command-line interface to perform common file operations like creating, deleting, reading, and writing files within a virtual environment.







\## Features



\- \*\*In-Memory File System\*\*: Simulates file system structures like Superblocks, Inodes, and File Tables entirely in memory.

\- \*\*Command-Line Shell\*\*: Interact with the virtual file system using a simple, custom shell.

\- \*\*File Operations\*\*: Supports a variety of commands:

&nbsp; - `creat <filename> <permission>`: Create a new regular file.

&nbsp; - `unlink <filename>`: Delete an existing file.

&nbsp; - `read <fd> <bytes>`: Read data from a file.

&nbsp; - `write <fd>`: Write data to a file.

&nbsp; - `ls`: List all files.

&nbsp; - `stat <filename>`: Display statistical information about a file.

\- \*\*Permission System\*\*: Basic read/write permissions for files.

\- \*\*Manual Pages\*\*: `man <command>` provides help for specific commands.



\## Technology



\- \*\*Language\*\*: C++

\- \*\*Core Concepts\*\*: Data Structures (Linked Lists), Memory Management, File System Architecture Simulation



\## Getting Started



Follow these instructions to compile and run the project.



\### Prerequisites



\- A C++ compiler (like G++ or the one included with Visual Studio).



\### Running the Application



1\.  \*\*Clone or download\*\* this repository.

2\.  \*\*Open a terminal\*\* or command prompt.

3\.  \*\*Navigate\*\* to the project directory:

&nbsp;   ```sh

&nbsp;   cd path/to/your/CVFS-Project

&nbsp;   ```

4\.  \*\*Compile\*\* the source code. Let's assume your file is named `cvfs.cpp`:

&nbsp;   ```sh

&nbsp;   g++ cvfs.cpp -o cvfs

&nbsp;   ```

5\.  \*\*Run\*\* the compiled executable:

&nbsp;   ```sh

&nbsp;   ./cvfs

&nbsp;   ```

The `CVFS >` shell prompt will appear, ready for your commands.

