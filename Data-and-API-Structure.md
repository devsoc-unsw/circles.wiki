# How is the database structured? 

There are three core terms to know **program**, **specialisation** and **course**.

## Program
Every student is enrolled in a program. This is their overall degree that they are taking, for example **[3778](https://www.handbook.unsw.edu.au/undergraduate/programs/2022/3778?year=2022)** which is the **undergraduate program for computer science**. 

All programs can be identified as a **4 digit number (####)**. 

In general, this is the highest level structure for any university degree.
### What is stored in programs? 
* Title (name of program)
* Code (4 digit number)
* Duration (Expected years till completion of degree)
* Faculty
* **Components** -------
* **Specialisation Structure** (Major + Minors) 
* **Non-Specialisation Structure** (Courses/Program structure that all students in the program must complete that cannot be found in a specialisation)
To determine whether a 

## Specialisation
Specialisation is the next level down and can be either a major or minor. A student can take none/multiple specialisations depending on their program. For example, assuming a student is enrolled in **3778**, they have a **compulsory major** and have an **optional minor**. This means that they could be completing a **major** [COMPY1](https://www.handbook.unsw.edu.au/undergraduate/specialisations/2022/COMPY1) and a **minor** [ACCTA2](https://www.handbook.unsw.edu.au/undergraduate/specialisations/2022/ACCTA2). 

If we think in terms of classes, each program is its own class with different conditions, some may offer majors and minors to choose from, some may only offer a major and some do not offer a major or minor. A specialisation is a subclass of its program and has its own mini structure and conditions that the student must complete. 

All specialisations can be identified as **5 letters + 1 number (&&&&&#)**.
### What is stored in specialisations?
* Title (name of specialisation)
* Code (5 letters + 1 number)
* Type (major/minor)
* UOC
* **Structure** (Core courses for the specialisation, electives etc.)

## Course
Finally there are courses, pretty self-explanatory. Each course has its own requirements before a student can be enrolled in it. This can include:
* Pre-requisites 
* Co-requisite/Exclusion 
* Minimum UOC (required)
* Minimum WAM (required) 
* Be enrolled in a specific Faculty/Specialisation/Program

These conditions can vary from very simple Overall, these conditions can be very difficult to process and due to the sheer amount of courses within UNSW can even be wrong as the handbooks can also have mistakes in them. 

Courses can be identified as **4 letters + 4 number (&&&&####)**. For example [COMP1511](https://www.handbook.unsw.edu.au/undergraduate/courses/2022/COMP1511?year=2022).

========================
Then explain the API + comment
========================