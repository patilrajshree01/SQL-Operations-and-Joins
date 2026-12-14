# SQL Practical – Tables, Constraints, Operations and Aggregate Functions

## 1. Create STUDENT Table

-- STEP 1: CREATE STUDENT TABLE

CREATE TABLE STUDENT (
    Student_ID INT PRIMARY KEY,
    Student_Name VARCHAR(50),
    Department VARCHAR(30)
);


## 2. Insert Data into STUDENT

-- STEP 2: INSERT DATA INTO STUDENT

INSERT INTO STUDENT VALUES
(1, 'Raj', 'Computer'),
(2, 'Sneha', 'AI & DS'),
(3, 'Rahul', 'Computer'),
(4, 'Priya', 'AI & DS'),
(5, 'Amit', 'Mechanical');

## 3. Create MARKLIST Table with Primary Key and Foreign Key

-- STEP 3: CREATE MARKLIST TABLE

CREATE TABLE MARKLIST (
    Mark_ID INT PRIMARY KEY,
    Student_ID INT,
    Subject_Name VARCHAR(50),
    Marks INT,
    FOREIGN KEY (Student_ID) REFERENCES STUDENT(Student_ID)
);

## 4. Insert Data into MARKLIST

-- STEP 4: INSERT DATA INTO MARKLIST

INSERT INTO MARKLIST VALUES
(101, 1, 'DBMS', 85),
(102, 2, 'DBMS', 92),
(103, 3, 'DBMS', 76),
(104, 4, 'DBMS', 88),
(105, 5, 'DBMS', 65);


## 5. Create FEES Table with Primary Key and Foreign Key

-- STEP 5: CREATE FEES TABLE

CREATE TABLE FEES (
    Fee_ID INT PRIMARY KEY,
    Student_ID INT,
    Amount INT,
    Payment_Status VARCHAR(20),
    FOREIGN KEY (Student_ID) REFERENCES STUDENT(Student_ID)
);

## 6. Insert Data into FEES

-- STEP 6: INSERT DATA INTO FEES

INSERT INTO FEES VALUES
(201, 1, 25000, 'Paid'),
(202, 2, 25000, 'Paid'),
(203, 3, 25000, 'Pending'),
(204, 4, 25000, 'Paid'),
(205, 5, 25000, 'Pending');


## 7. Display All Tables

-- STEP 7: DISPLAY ALL TABLES

SELECT * FROM STUDENT;
SELECT * FROM MARKLIST;
SELECT * FROM FEES;


## 8. Create EMPLOYEE Table

-- STEP 8: CREATE EMPLOYEE TABLE

CREATE TABLE EMPLOYEE (
    Emp_ID INT PRIMARY KEY,
    Emp_Name VARCHAR(50),
    Department VARCHAR(30),
    Salary INT
);
\

## 9. Insert Data into EMPLOYEE

-- STEP 9: INSERT DATA INTO EMPLOYEE

INSERT INTO EMPLOYEE VALUES
(1, 'Raj', 'Computer', 30000),
(2, 'Sneha', 'AI & DS', 45000),
(3, 'Rahul', 'Computer', 25000),
(4, 'Priya', 'AI & DS', 40000),
(5, 'Amit', 'Mechanical', 20000);


## 10. ALTER – Add New Column

-- STEP 10: ADD NEW COLUMN

ALTER TABLE EMPLOYEE
ADD COLUMN City VARCHAR(30);


## 11. ALTER – Rename Column

-- STEP 11: RENAME COLUMN

ALTER TABLE EMPLOYEE
RENAME COLUMN City TO Location;


## 12. Display EMPLOYEE Table


-- STEP 12: DISPLAY EMPLOYEE TABLE

SELECT * FROM EMPLOYEE;


## 13. SELECT and FROM


-- STEP 13: SELECT ALL EMPLOYEE RECORDS

SELECT * FROM EMPLOYEE;

## 14. ORDER BY – Ascending Order


-- STEP 14: SORT SALARY IN ASCENDING ORDER

SELECT * FROM EMPLOYEE
ORDER BY Salary ASC;


## 15. WHERE – Equal To (=)


-- STEP 15: SALARY EQUAL TO 30000

SELECT * FROM EMPLOYEE
WHERE Salary = 30000;


## 16. WHERE – Greater Than (>)

-- STEP 16: SALARY GREATER THAN 30000

SELECT * FROM EMPLOYEE
WHERE Salary > 30000;


## 17. WHERE – Less Than (<)


-- STEP 17: SALARY LESS THAN 30000

SELECT * FROM EMPLOYEE
WHERE Salary < 30000;


## 18. Aggregate Function – COUNT()

-- STEP 18: COUNT TOTAL EMPLOYEES

SELECT COUNT(*) AS Total_Employees
FROM EMPLOYEE;


## 19. Aggregate Function – SUM()
]
-- STEP 19: CALCULATE TOTAL SALARY

SELECT SUM(Salary) AS Total_Salary
FROM EMPLOYEE;


## 20. Aggregate Function – AVG()


-- STEP 20: CALCULATE AVERAGE SALARY

SELECT AVG(Salary) AS Average_Salary
FROM EMPLOYEE;


## 21. WHERE – Less Than (<)


-- STEP 21: DISPLAY EMPLOYEES WITH SALARY LESS THAN 30000

SELECT * FROM EMPLOYEE
WHERE Salary < 30000;


## Tools Used

- MySQL
- OneCompiler
- GitHub

## Project Overview

This practical demonstrates table creation, primary and foreign key constraints, data insertion, ALTER operations, SELECT queries, WHERE conditions, ORDER BY, and aggregate functions.

Screenshots of SQL queries and their outputs are included in this repository.
