# Student Management System using C

## 1. Project Overview

The Student Management System is a console-based application developed using C programming.

The main purpose of this project is to manage student information in an organized and efficient way.

It maintains student details such as:
- Roll Number
- Student Name
- Percentage

## 2. Technologies Used

- Programming Language: C
- Compiler: GCC
- Data Structure: Singly Linked List
- File Handling: C File Operations
- Build Tool: Makefile

## 3. Concepts Used

- Structures
- Pointers
- Singly Linked Lists
- Functions
- Dynamic Memory Allocation
- String Handling
- Sorting Techniques
- File Handling
- Makefile

## 4. Project Features

1. Display student details.
2. Modify student information.
3. Sort students by roll number.
4. Sort student names alphabetically.
5. Sort students by percentage.
6. Save student records into a file.

## 5. Data Structure

A singly linked list is used to maintain student records.

Each node contains:
- Roll number
- Student name
- Percentage
- Pointer to the next node

This approach supports dynamic memory allocation.

## 6. File Handling

The project uses `student.dat` to store student records.

The `fprintf()` function writes student information into the file, and `fclose()` closes the file after saving.

## 7. Compilation Using Makefile

The Makefile automates the compilation and linking of multiple C source files.

Run the following command:

```bash
make
```

To execute the application:

```bash
./student
```

To remove generated object files and the executable:

```bash
make clean
```

## 8. Advantages

- Easy student record management.
- Saves time compared to manual record maintenance.
- Supports modification and sorting.
- Uses dynamic memory allocation.
- Provides file-based record storage.
- Modular code makes maintenance easier.

## 9. Future Enhancements

- Add student search functionality.
- Add student deletion functionality.
- Load saved records automatically at startup.
- Add input validation.
- Integrate database connectivity.
- Develop a graphical user interface.

## 10. Conclusion

This project helped me gain practical knowledge of C programming, pointers, structures, linked lists, sorting and file handling.

It provides a simple way to manage student records in an organized manner.
