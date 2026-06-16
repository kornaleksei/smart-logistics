Задача: Вторая зарплата
~~~sql

SELECT MAX(salary) AS second_max
FROM "Employee"
WHERE salary < (SELECT MAX(salary)
                FROM "Employee");

~~~