 Inheritance - UMaT Management System

 Project Description

This project is a simple Object-Oriented Programming (OOP) application developed in Python to demonstrate the concept of *inheritance*. The system models different types of people within the University of Mines and Technology (UMaT), where all individuals share common information but have unique responsibilities based on their roles.

The project was developed as part of an Object-Oriented Programming practical assignment.

---

 Objectives

The main objective of this project is to demonstrate the use of:

- Classes and objects
- Inheritance
- Constructors (__init__)
- The super() function
- Method overriding
- Encapsulation of attributes and methods

---

## Classes

### Person (Parent Class)

The Person class represents the common characteristics shared by everyone on campus.

*Attributes*
- Name
- Age

*Method*
- display_info() – Displays the person's information.

---

### Student (Child Class)

The Student class inherits from the Person class.

*Additional Attribute*
- Student ID

*Additional Method*
- enroll_course() – Simulates enrolling in a course.

The display_info() method is overridden to include the student's ID while still displaying the inherited information using super().

---

### Lecturer (Child Class)

The Lecturer class also inherits from the Person class.

*Additional Attribute*
- Employee ID

*Additional Method*
- teach_course() – Simulates teaching a course.

---

## Features

- Demonstrates inheritance between parent and child classes.
- Uses super() to initialize inherited attributes.
- Shows method overriding.
- Creates objects of both Student and Lecturer.
- Demonstrates inherited and unique methods.

---

## Technologies Used

- Python 3

---

## Repository Structure


inheritance-umat-management-system/
│
├── main.py
└── README.md


---

## How to Run

1. Ensure Python 3 is installed.
2. Download or clone this repository.
3. Open a terminal in the project directory.
4. Run the program using:

bash
python main.py


---

## Expected Output

The program displays the details of a student and a lecturer, demonstrating inherited methods, overridden methods, and role-specific actions such as enrolling in and teaching a course.

---

## Author

*Bless Gmasauyaan Ntebe*

Department of Electrical and Electronic Engineering

University of Mines and Technology (UMaT), Tarkwa
