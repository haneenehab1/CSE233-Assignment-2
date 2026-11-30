Assignment 2

# Description

This project demonstrates fundamental Operating Systems concepts using the C programming language and Linux commands.

The project covers process creation, background execution, process control, linking multiple C source files, and loading shared libraries.

It was developed as part of the CSE233 Operating Systems course at Alamein International University.

# Table of Contents

- [Features](#features)
- [Technologies Used](#technologies-used)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage](#usage)
- [Screenshots](#screenshots)
- [License](#license)
- [Author](#author)

# Features

- Create processes using the `fork()` system call.
- Run processes in the background.
- Monitor and terminate processes using Linux commands.
- Pause and resume processes using signals.
- Compile and link multiple C source files.
- Inspect dynamically linked libraries using `ldd`.
- Automate compilation using a Makefile.

# Technologies Used

- C Programming Language
- GCC (GNU Compiler Collection)
- Linux / Ubuntu
- GNU Make
- Git and GitHub

# Project Structure

```text
CSE233-Assignment-2/
│
├── Screenshots/
│   ├── 01-process-creation.png
│   ├── 02-background-process.png
│   ├── 03-kill-process.png
│   ├── 04-pause-process.png
│   ├── 05-resume-process.png
│   ├── 06-linker-compilation.png
│   ├── 07-modified-linker.png
│   ├── 08-simple-program.png
│   ├── 09-loader-libraries.png
│   └── 10-makefile.png
│
├── process_creation.c
├── file1.c
├── file2.c
├── simple_program.c
├── Makefile
├── answers.txt
├── README.md
└── LICENSE
```

# Installation

# Requirements

Before running the programs, make sure the following tools are installed:

- GCC compiler
- GNU Make
- Linux operating system

To install GCC and Make on Ubuntu:

```bash
sudo apt update
sudo apt install gcc make
```

# Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/CSE233-Assignment-2.git
```

Navigate to the project directory:

```bash
cd CSE233-Assignment-2
```

# Usage

# 1. Compile All Programs

Use the Makefile to compile all examples:

```bash
make
```

# 2. Process Creation

Run the process creation program:

```bash
./process_creation
```

This demonstrates how `fork()` creates parent and child processes.

# 3. Linker Example

Run the linked program:

```bash
./output_program
```

The program demonstrates linking two separate C files.

# 4. Loader Example

Run the simple program:

```bash
./simple_program
```

Inspect its shared libraries:

```bash
ldd simple_program
```

# 5. Process Management Commands

Start a background process:

```bash
sleep 300 &
```

Display background jobs:

```bash
jobs
```

Find running processes:

```bash
ps aux | grep sleep
```

Pause a process:

```bash
kill -STOP PID
```

Resume a process:

```bash
kill -CONT PID
```

Terminate a process:

```bash
kill PID
```

# 6. Clean Compiled Files

To remove generated object files and executables:

```bash
make clean
```

# Screenshots

The `Screenshots` directory contains terminal screenshots demonstrating compilation, program execution, process management, linking, loading, and Makefile testing.

# License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

# Author

*Haneen Ehab*

Computer Science and Artificial Intelligence  
Alamein International University

# Acknowledgments

Developed as part of the CSE233 Operating Systems course.

A short break with a Banana can make longer programming practice sessions more enjoyable.   
