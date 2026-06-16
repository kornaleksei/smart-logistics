Задача: Клиенты без заказов
~~~sql

SELECT "Customers".id, "Customers".name
FROM "Customers" c
LEFT JOIN "Orders" o ON c.id = o."customerId"
WHERE o.id IS NULL;

~~~
