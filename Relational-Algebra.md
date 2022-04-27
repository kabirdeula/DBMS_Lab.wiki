# Relational Algebra 01

Consider the following relation:

employee(eName, street, eCity)

works(eName, companyName, salary)

company(companyName, cCity)

manages(eName, managerName)

1. Display name of all the employee who works in '<a href="https://www.nccs.edu.np"><abbr title="National College of Computer Studies">NCCS</abbr></a>' company.

2. Display name of all employees who don't work in any company.

3. Count total number of employee who work in '<a href="https://www.nccs.edu.np"><abbr title="National College of Computer Studies">NCCS</abbr></a>' and having salary greater than 50,000.

4. Insert a new record in company table and in employee table.

5. Delete information of employee whose name is '<a href="https://github.com/ZXY-CC-3ag13">Chandan</a>'.

6. List out the name of employee and salary who is managed by manager 'Manish'.

# Relational Algebra 02

Consider the following relational schema and solve with relational algebra.

Restaurant(rName, rLocation, foName)

Cook(coName, coSpeciality)

Workstat(coName, rName, workingHr, shift)

Food(foName, coName, category)

1. Select name and location of all restaurant.

2. Retrieve name and location of restaurant on which at least one cook works.

3. Find the working hour of cook name 'Situ'.

4. Use join to select name of restaurant where food of category breakfast is available.

5. Insert new data in restaurant table.

6. Find the name of cook who works in '<abbr title="Kentucky Fried Chicken">KFC</abbr>'.

7. Find the total number of cook working according to shift.

8. Select name of the foods cooked by 'Ramesh'.

# Relational Algebra 03

Consider a following table.

Employee(<u>eID</u>, eName, gender, address, salary)

1. Find the name and address of an employee whose name is 'Hari'.

2. Find the name, address and salary of an employee whose gender is 'Male' and salary is greater than 10000.

3. Insert one record on employee table.

4. Delete the record of employee whose id is 102.

5. Find the total number of employee who have salary greater than 20000.

6. Find the average salary of employees.

7. Find the maximum and minimum salary of employees.

# Relational Algebra 04

Consider a following table.

Employee(<u>eID</u>, eName, gender, address, salary, <u>dID</u>)

Department(<u>dID</u>, dName, workingHr)

1. Find the name of employee who works in '<abbr title="Bachelor of Computer Application">BCA</abbr>' department.

2. Find out max salary of employee of '<abbr title="Computer Science and Information Technology">CSIT</abbr>' department.

3. Find the dID of an employee whose name is 'Hari'.

4. Find the working hour of employee whose salary is greater then 10000 and address is 'Kathmandu'.

5. Insert one record in employee.

6. Insert one record in department.

7. Delete a record of employee who works in '<abbr title="Bachelor in Information Management">BIM</abbr>' department and name is 'Ram'.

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

Enroll(<u>regNo</u>, <u>coCode</u>, marks)

1. List the name of all student college name and the place where they study.

2. Find the age of student who have enrolled in course '<abbr title="Database Management System">DBMS</abbr>'.

3. Find the course that have highest number of credits.

4. Find the course that have lowest number of credits.

5. Insert one record of student.

6. Find the average age of student.

7. Find the name of student whose marks is greater than 60 in '<abbr title="Database Management System">DBMS</abbr>'.

8. Increase the age of students who live in Kathmandu by 1.

9. Find the course title studied by 'Ram'.

# Relational Algebra 07

Consider a following relation:

tblBook(<u>ID</u>, title, type, <u>authorID</u>, <u>editorID</u>, <u>translatorID</u>)

tblAuthors(<u>ID</u>, firstName, lastName)

tblEditor(<u>ID</u>,  firstName, lastName)

tblTranslator(<u>ID</u>, firstName, lastName)

1. Display the names of the book and first name of corresponding author using join on books and author table.

2. List the records of book and their translator's first name and last name by using inner join.

3. List the records of book with the names of translators using left outer join on books and translators table.

4. Show the basic information (i.e. ID and title) along with the last name of the corresponding editors in ascending order by id.

5. List all the first names of editors along with the basic book information translated by them using right outer join on books and editors table.

6. Join and display all the records of books and authors table keeping all the records from both table. (use full outer join).

7. Join all the above tables to get the information about all of the books, authors, editors, and translators in one table.

# Relational Algebra 08

Consider a following relation:

Suppliers (<u>sID</u>, sName, address)

Parts (<u>pID</u>, pName, color)

Catlog (<u>sID</u>, <u>pID</u>, cost)

1. Find the name of suppliers who supply only red color parts.

2. Find the name of parts supplied by 'Hanuman Store'.

3. Increase the cost of catalog by 40%.

4. Change the color of parts to grey whose pID is 101.

5. Find the name of supplier who supply red color parts.

6. Find the pName of parts for which there is some supplier.

7. Find the sName of suppliers who supply every part.

8. Find the sID of suppliers who charge more for some part than average cost of that part (averaged over all the suppliers who supply that part)

9. Find the sID of suppliers who supply every red part.

10. Find the sID of suppliers who supply a red part and a green part.

11. Find the sID of suppliers who supply a red part or a green part.

# Relational Algebra 09

Consider a following relation:

Company (<u>companyID</u>, companyName, address, phone, estdYear)

Jobs (<u>jID</u>, jTitle, jDescription, <u>companyID</u>, postedDate,  lastDateofApplication)

Applicant (<u>appID</u>, fullName, email, phone)

ApplicationSubmission (<u>jID</u>, <u>appID</u>, submittedDate)

1. Find the list of all the companies that were established in the year 2018.

2. Find the name and phone number of all applicants.

3. Delete all the companies which have never posted any jobs.

4. Find how many applicants were submitted on 2022/04/07.

5. Find how many jobs are submitted by each company.

# Relational Algebra 10

Consider a following relational database:

Teacher (<u>TID</u>, TName, address, phone, age)

Teach (<u>TID</u>, <u>SID</u>)

Subject (<u>SID</u>, SubName)

1. Find the name of teacher that are from 'Bhaktapur' or 'Kathmandu'.

2. Find the name of teacher who teaches '<abbr title="Database Management System">DBMS</abbr>'.

3. Delete the subject which is taught by 'Ramesh'.

4. Add one row in Teacher Table.

5. Find out the name of teacher having maximum and minimum age.

# Relational Algebra 11

Consider the following relational schema:

Student (name, <u>rollNumber</u>, address, main)

Admission (<u>rollNumber</u>, course, semester)

Faculty (course, faculty, semester)

Offering (branch. course)

1. The names of students admitted in a particular course in a given semester.

2. Students who have taken all course offered by the faculty 'Amrit'.

3. All the course taken by student 'Amit'.

4. Name all the faculty who had taught student 'Amit'.

5. Find the name of all students who are studying same course.

# Relational Algebra 12

Consider the relational database shown below:

Employee (empName, street, city)

Works (empName, compName, salary)

Manager (empName, managerName)

1. Modify the database so that 'Ajay' now lives in 'Kathmandu'.

2. Give all employees of 'KEC Publications' a 10% raise in salary.

3. Give all manager of 'KEC Publications' a 15% raise in salary.

# Relational Algebra 13

Consider the relational database shown below:

**employees** (<u>employeeID</u>, firstName, lastName, email, phoneNumber, hireDate, <u>jobID</u>, salary, commissionPct, <u>managerID</u>, <u>departmentID</u>)

**departments** (<u>departmentID</u>, departmentName, <u>managerID</u>, <u>locationID</u>, <u>countryID</u>)

**locations** (<u>locationID</u>, streetAddress, postalCode, city, stateProvince)

**countries** (<u>countryID</u>, countryName, <u>regionID</u>)

**jobs** (<u>jobID</u>, jobTitle, minSalary, maxSalary)

**jobHistory** (<u>employeeID</u>, startDate, endDate, <u>jobID</u>, <u>departmentID</u>)

1. Display the last name and salary of employees earning more than 150000.

2. Display the last name and department number for employee number 176.

3. Display the last name and job title of all employees who do not have a manager.

4. Display the last name, salary and commission for all employees who earn commissions.

5. Display the employee number, last name, salary, and the salary increased by 15.5% for each employee.

6. Find the highest, lowest, sum and average salary of all employees.

7. Display the number of people with the same job.

# Relational Algebra 14

Consider the relational database shown below:

Customer (<u>cNo</u>, cName, cAddress, cContact)

Purchase (<u>cNo</u>, <u>pID</u>)

Product (<u>pID</u>, pName, price, quantity)

1. Find the names of all products having price 1000.

2. Find the name of those customers who purchased Dell Laptop.

3. Find the total number of products purchased by customer 'Ram'.

4. Increase price of all products by 5%.

5. Find total price of Apple Mobiles.

# Relational Algebra 15

Consider the relational database shown below:

Department (<u>deptNo</u>, dName, city)

Employee (<u>empID</u>, eName, salary)

Works (<u>deptNo</u>, <u>empID</u>)

1. Insert one record in each table.

2. Display the name of the employees.

3. Find the name of employee whose salary is greater than 10000.

4. Find the department name of the employee 'Binek'.

# Relational Algebra 16

Consider the relational database shown below:

Lecturer (<u>sn</u>, lName, status)

Subject (<u>sCode</u>, sName, credit)

Taught (<u>sCode</u>, <u>sn</u>, semester)

1. Display the name of all lecturers.

2. Display the name of those lecturers whose status is 'Full'.

3. List the name of all the subjects of 6 credit hours.

4. Update the status of lecturer 'John' with 'Sen lecturer'.

5. Delete the lecturer 'John' from the lecturer relation.