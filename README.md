# Assig2-OS
Operating Systems - Assignment 2
Name: Hassan Hisham Hassan
ID: 24102349
Course: CSE233 - Operating Systems

About the Project
This repo has my C programs and answers for the second Operating Systems assignment. The main focus is practicing process creation in Linux using fork(), linking multiple C files together, and checking dynamic libraries for compiled binaries.

Exercises Included
- Exercise 1 (Process Creation): Uses the fork() system call in fork.c to create a child process from a parent process and print their PIDs.
- Exercise 5 (Role of the Linker): Splits a program across file1.c and file2.c to show how the linker connects function calls between separate files.
- Exercise 6 (Role of the Loader): Compiles simple_program.c and uses the ldd command to view the shared libraries loaded at runtime.

Project Files
- fork.c: Process creation using fork()
- file1.c: Contains the hello() function
- file2.c: Main file that calls hello()
- simple_program.c: Basic program for checking shared libraries
- Makefile: Automates compiling and cleaning the binaries
- answers.txt: Written explanations and code comments
- LICENSE: MIT License

Requirements & Running
You need a Linux environment (or WSL) with gcc and make installed. If they aren't installed, run:
sudo apt update && sudo apt install gcc make

To compile all files at once, run:
make

To run each program:
./fork
./output_program
./simple_program

To check the dynamic libraries used by the simple program:
ldd simple_program

To remove the compiled files when done:
make clean

License
MIT License
