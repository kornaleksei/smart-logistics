Задача: Поиск дубликатов email
~~~sql

SELECT email, COUNT(*)
FROM "Person"
GROUP BY email HAVING COUNT(*) > 1;

~~~
