# Student Record Management System (Mini Project – II)

A menu-driven **Student Record Management System** implemented in **C** using a singly linked list, dynamic memory allocation, modular programming, searching, sorting, and binary/text file handling.

---

## Features

- **Add Record (`a/A`):** Dynamically allocates a new student node and automatically assigns the smallest available positive integer as a unique roll number (e.g., if `1, 2, 4, 5` exist, the next assigned roll number is `3`).
- **Delete Record (`d/D`):** Delete by **Roll Number** (`R/r`) or **Name** (`N/n`). If duplicate names exist, all matching records are displayed with their roll numbers so the exact record can be chosen for deletion.
- **Display Records (`s/S`):** Displays all student records in a formatted table (`Roll No.`, `Name`, `Percentage`). Handles empty lists gracefully.
- **Modify Record (`m/M`):** Search by **Roll Number** (`R/r`), **Name** (`N/n`), or **Percentage** (`P/p`) to update the student's name and percentage while keeping the roll number unchanged. Handles duplicate matches via roll number selection.
- **Sort List (`t/T`):** Sort records alphabetically by **Name** (`N/n`) or in descending order by **Percentage** (`P/p`).
- **Reverse List (`r/R`):** Reverses the singly linked list in-place by rearranging node pointers (without creating duplicate nodes).
- **Delete All Records (`l/L`):** Frees all dynamically allocated nodes from memory and resets the head pointer to `NULL` without modifying `student.dat`.
- **Save Records (`v/V`):** Saves all current in-memory records to `student.dat`.
- **Auto-Load on Startup:** Automatically loads saved records from `student.dat` when the program starts (or initializes an empty list if the file does not exist).
- **Exit (`e/E`):** Prompts the user to either **Save and Exit** (`S/s`) or **Exit Without Saving** (`E/e`). All dynamically allocated memory is freed before termination.

---

## Data Structure

Each student record is represented by the following structure (defined in `student.h`):

```c
struct student
{
    int rollno;
    char name[50];
    float percentage;
    struct student *next;
};
