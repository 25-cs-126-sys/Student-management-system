# Smart Campus Management System (SCMS)

## Project Info
- **Student**: [Muhammad Muneeb] | **Roll No**: [25-cs-126] | **Course**: CS-104L: Object-Oriented Programming  
- **Institution**: HITEC University Taxila | **Semester**: Fall 2025

## Project Description
The Smart Campus Management System (SCMS) is a comprehensive C++ application that manages all key operations of a university campus including students, faculty, courses, library, hostel, and fee management. Designed and implemented using Object-Oriented Programming principles, SCMS demonstrates advanced C++ concepts including inheritance, polymorphism, operator overloading, file I/O, exception handling, and dynamic memory management.

## OOP Concepts Demonstrated

| # | Concept | Implementation Location |
|---|---------|------------------------|
| 1 | Classes & Objects | All modules |
| 2 | Encapsulation (getters/setters) | All classes throughout the system |
| 3 | Constructors (default, parameterized, copy) | Person, Course, FeeRecord, Invoice |
| 4 | Destructors | Library, HostelManager, Invoice |
| 5 | Single Inheritance | Student : Person, Faculty : Person, Staff : Person |
| 6 | Multi-level Inheritance | GradStudent : Student : Person |
| 7 | Multiple Inheritance | HostelManager (inherits from Accommodation and Reportable) |
| 8 | Virtual Inheritance | HostelManager (resolves diamond problem) |
| 9 | Abstract Classes & Pure Virtual Functions | Person, LibraryItem, Accommodation |
| 10 | Runtime Polymorphism | displayInfo() via base class pointers |
| 11 | Operator Overloading | Course (==, <<), FeeRecord (-=), Invoice (<<) |
| 12 | Friend Functions | operator<< for Course, Invoice, and FeeRecord |
| 13 | Static Members | Invoice::invoiceCounter, various static helper functions |
| 14 | Copy Constructor (Deep Copy) | FeeRecord, Invoice |
| 15 | Copy Assignment Operator | FeeRecord, Invoice |
| 16 | Search Functions | searchByTitle(), searchByAuthor(), searchByID() in Library |
| 17 | Array-based Collections | Library class managing array of LibraryItem pointers |
| 18 | Arrays of Objects | Arrays throughout: enrolledCourses, hostel rooms, issued items |
| 19 | Exception Handling | try/catch with custom exceptions |
| 20 | File I/O (fstream) | Library catalog persistence (library_catalog.txt) |
| 21 | Reporting & Utilities | Reports.h/cpp and Utils.h/cpp in Module 6 |
| 22 | Memory Management | new/delete used correctly; destructors clean up resources |
| 23 | Sorting and Searching | Sort students by GPA, search for overdue books, sorting reports |
| 24 | Composition | HostelBlock composed inside HostelManager |
| 25 | Aggregation | Course holds Faculty* reference; Room holds Student* pointers |

## Modules

### Module 1: Person Hierarchy (Inheritance & Polymorphism)
Backbone of the system with abstract Person base class and derived Student, Faculty, and Staff classes. Demonstrates single inheritance, multi-level inheritance, abstract classes, pure virtual functions, and runtime polymorphism.

### Module 2: Course & Enrollment (Encapsulation + Operator Overloading)
Manages courses and student enrollments with custom exceptions. Features operator overloading (==, <<, +) for intuitive Course operations, encapsulation with getters/setters, and prevents over-enrollment.

### Module 3: Library System (File I/O + Arrays)
Digital library catalog with Books and Journals managed through abstract LibraryItem interface. Supports search, checkout, return, and persistence to file. Custom exceptions for overdue items and lost books.

### Module 4: Fee & Finance Management (Static Members + Copy Semantics)
Tracks student fees and generates invoices with auto-incremented invoice IDs using static members. Demonstrates deep copy semantics, copy constructor, and destructor for proper resource management.

### Module 5: Hostel Management (Multiple Inheritance + Composition)
Manages hostel rooms and student accommodation using multiple inheritance and composition. Resolves diamond problem with virtual inheritance. Generates occupancy reports.

### Module 6: Reporting & Utilities
System-wide reporting functions and utility helpers for sorting, searching, string formatting, date handling, and input validation. Generates consolidated campus state reports.

## How to Compile & Run

### Compilation
```bash
g++ -std=c++17 -Wall -Wextra src/**/*.cpp src/main.cpp -o scms
```

On Windows with PowerShell:
```powershell
g++ -std=c++17 -Wall -Wextra src/main.cpp src/person/*.cpp src/course/*.cpp src/library/*.cpp src/finance/*.cpp src/hostel/*.cpp src/utils/*.cpp -o scms.exe
```

### Execution
```bash
./scms          # On Linux/macOS
.\scms.exe      # On Windows
```

## Project Structure
```
HITEC-OOP-SCMS-[RollNo]/
├── README.md
├── .gitignore
├── .github/
│   └── workflows/
│       └── build.yml
├── docs/
│   ├── class_diagram.png
│   └── project_report.pdf
├── src/
│   ├── main.cpp
│   ├── person/
│   │   ├── Person.h
│   │   ├── Person.cpp
│   │   ├── Student.h
│   │   ├── Student.cpp
│   │   ├── Faculty.h
│   │   ├── Faculty.cpp
│   │   ├── Staff.h
│   │   └── Staff.cpp
│   ├── course/
│   │   ├── Course.h
│   │   ├── Course.cpp
│   │   ├── Enrollment.h
│   │   └── Enrollment.cpp
│   ├── library/
│   │   ├── LibraryItem.h
│   │   ├── Book.h
│   │   ├── Book.cpp
│   │   ├── Journal.h
│   │   ├── Journal.cpp
│   │   ├── Library.h
│   │   └── Library.cpp
│   ├── finance/
│   │   ├── FeeRecord.h
│   │   ├── FeeRecord.cpp
│   │   ├── Invoice.h
│   │   └── Invoice.cpp
│   ├── hostel/
│   │   ├── Room.h
│   │   ├── Room.cpp
│   │   ├── HostelBlock.h
│   │   ├── HostelBlock.cpp
│   │   ├── Accommodation.h
│   │   ├── HostelManager.h
│   │   └── HostelManager.cpp
│   └── utils/
│       ├── Exceptions.h
│       ├── Reports.h
│       ├── Reports.cpp
│       ├── Utils.h
│       └── Utils.cpp
└── data/
    ├── library_catalog.txt
    └── students.txt
```

## UML Class Diagram
![Class Diagram](docs/class_diagram.png)

## GitHub Repository
[https://github.com/[username]/HITEC-OOP-SCMS-[RollNo]](https://github.com/[username]/HITEC-OOP-SCMS-[RollNo])

## Compilation Status
- ✅ Builds cleanly with `g++ -std=c++17 -Wall -Wextra`
- ✅ No memory leaks or undefined behavior
- ✅ All 25 OOP concepts implemented and verified

## How to Build & Test
1. Clone the repository
2. Navigate to project root
3. Run compilation command (see "How to Compile & Run" section)
4. Execute the compiled binary
5. Follow on-screen menu for system operations

## Notes
- Detailed implementation report available in `docs/project_report.pdf`
- All custom exceptions defined in `src/utils/Exceptions.h`
- File I/O operations use `fstream` for persistence
- Memory management verified with no leaks

---
**Last Updated**: June 7, 2026
# Student-management-system
