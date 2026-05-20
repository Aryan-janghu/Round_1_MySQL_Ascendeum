# Round_1_MySQL_Ascendeum
Round 1 solutions

1. Write a query to calculate the average age of employees in each department. dept_name and average age

Solution :

select D.name, AVG(E.age) as avg_age
from departments D
join employees E
on D.id=E.department_id
group by D.name;

Output:

174 ms
+------------+---------+
| name | avg_age |
+------------+---------+
| IT | 37.5500 |
| HR | 38.4000 |
| Finance | 41.4500 |
| Marketing | 41.4000 |
| Operations | 38.5500 |
+------------+---------+

2. Write a query to find the department with the highest number of employees whose age is above 40. 

solution:

select D.name, count(E.age) as age_count
from departments D
Right join employees E
on D.id=E.department_id
where E.age>40
group by D.name
order by age_count DESC
limit 1

Output:

152 ms
+------------+-----------+
| name | age_count |
+------------+-----------+
| Operations | 101 |
+------------+-----------+

3. Write a query to retrieve the count of employees who have in joined in last 100 days.

solution:

select count(*) as count_of_employee from employees as E where E. joining_date >= curdate() - interval 100 day

Output:

173 ms
+-------------------+
| count_of_employee |
+-------------------+
| 100 |
+-------------------+

4. Write a query to update the joining date of all employees in the HR department to the yesterday.

solution 1 directly using ID:

update employees
set joining_date=current_date-interval 1 Day
where department_id = 2

solution 2 using department name:

update employees as E
Left join departments as D
on E.department_id = D.id
set E.joining_date=current_date-interval 1 Day
where D.name='HR'


5. Write a query to retrieve the count of employees who have in joined in last 100 days.select D.name, AVG(E.age) as avg_age

solution : 

select count(*) as count_of_employee from employees as E where E. joining_date >= curdate() - interval 100 day

Output:

156 ms
+-------------------+
| count_of_employee |
+-------------------+
| 280 |
+-------------------+




