# Relational Algebra 01

Consider the following relation:

employee(eName, street, eCity)

works(eName, companyName, salary)

company(companyName, cCity)

manages(eName, managerName)

1. Display name of all the employee who works in <a href="https://www.nccs.edu.np"><abbr title="National College of Computer Studies">NCCS</abbr></a> company.
2. Display name of all employees who don't work in any company.
3. Count total number of employee who work in <a href="https://www.nccs.edu.np"><abbr title="National College of Computer Studies">NCCS</abbr></a> and having salary greater than 50,000.
4. Insert a new record in company table and in employee table.
5. Delete information of employee whose name is <a href="https://github.com/ZXY-CC-3ag13">Chandan</a>.
6. List out the name of employee and salary who is managed by manager "Manish".

# Relational Algebra 02

Consider the following relational schema and solve with relational algebra.

Restaurant(rName, rLocation, foName)

Cook(coName, coSpeciality)

Workstat(coName, rName, workingHr, shift)

Food(foName, coName, category)

1. Select name and location of all restaurant.
2. Retrieve name and location of restaurant on which at least one cook works.
3. Find the working hour of cook name Situ.
4. Use join to select name of restaurant where food of category breakfast is available.
5. Insert new data in restaurant table.
6. Find the name of cook who works in KFC.
7. Find the total number of cook working according to shift.

# Relational Algebra 03

Consider a following table.

Employee(<u>eID</u>, eName, gender, address, salary)

1. Find the name and address of an employee whose name is 'Hari'.
2. Find the name, address and salary of an employee whose gender is male and salary is greater than 10000.
3. Insert one record on employee table.
4. Delete the record of employee whose id is 102.
5. Find the total number of employee who have salary greater than 20000.
6. Find the average salary of employees.
7. Find the maximum and minimum salary of employees.

# Relational Algebra 04

Consider a following table.

Employee(<u>eID</u>, eName, gender, address, salary, dID)

Department(<u>dID</u>, dName, workingHr)

1. Find the name of employee who works in <abbr title="Bachelor of Computer Application">BCA</abbr> department.
2. Find out max salary of employee of <abbr title="Computer Science and Information Technology">CSIT</abbr> department.
3. Find the dID of an employee whose name is 'Hari'.
4. Find the working hour of employee whose salary is greater then 10000 and address is 'Kathmandu'.
5. Insert one record in employee.
6. Insert one record in department.
7. Delete a record of employee who works in <abbr title="Bachelor in Information Management">BIM</abbr> department and name is 'Ram'.
8. Do the left join for Employee and Department.

# Relational Algebra 05

Consider a following table:

Student(<u>sID</u>, sName, address, age)

1. Display all the names.
2. Display only those names whose age equals 21.

# Relational Algebra 06

Consider a following relation:

College(<u>coCode</u>, cName, location)

Student(<u>regNo</u>, fName, lName, age)

Course(<u>coCode</u>, title, credit)

Enroll(<u>regNo</u>, coCode, marks)

1. List the name of all student college name and the place where they study.
2. Find the age of student who have enrolled in course 'DBMS'.
3. Find the course that have highest number of credits.
4. Find the course that have lowest number of credits.
5. Insert one record of student.
6. Find the average age of student.
7. Find the name of student whose marks is greater than 60 in 'DBMS'.
8. Increase the age of students who live in Kathmandu by 1.
9. Find the course title studied by 'Ram'.