-- Schema SQL

create table products(
  	product_id int primary key auto_increment,
  	name varchar(50),
  	price int,
  	description varchar(200)
);

CREATE TABLE customers(
	id int primary key auto_increment,
  	name varchar(50),
  	email varchar(50),
  	address varchar(50)
);
 
create table orders(
  	id INT PRIMARY KEY AUTO_INCREMENT,
    customer_id INT,
    order_date DATE,
    total_amount INT,
  	product_id int,
    CONSTRAINT fk_orders_customer
        FOREIGN KEY (customer_id)
        REFERENCES customers(id),
  	CONSTRAINT fk_product
       FOREIGN KEY (product_id)
       REFERENCES products(product_id)
);

insert into products(name, price, description)
values ('fan',1000.00,'top seller with lower price'),
('Air Conditioner', 499.99, 'Energy efficient AC unit'),
('Refrigerator', 899.50, 'Double door fridge'),
('Washing Machine', 650.00, 'Front load washing machine'),
('Microwave Oven', 120.75, 'Compact kitchen microwave');

insert into customers(name, email, address)
 values ('Raj','Raj@gmail.com',' thiruvanmiyur'),
 ('Balan','Balan@gmail.com',' velachery'),
 ('Ravi','Ravi@gmail.com',' Anna nagar'),
 ('Tej','Tej@gmail.com',' adyar'),
 ('Poo','Poo@gmail.com',' besant nagar'),
 ('Jani','Jani@gmail.com',' guindy'),
 ('Arun','Arun@gmail.com','Taramani');

INSERT INTO orders(customer_id, order_date, total_amount, product_id)
VALUES 
(1,'2025-10-12',1500.00,1),
(2, '2025-02-15', 899.50,3),
(1, '2025-01-05', 120.75,5),
(3, '2025-04-20', 650.00,5),
(4, '2025-03-16', 510.00,2),
(2, '2025-05-12', 49.99,4);

 


-- 1. Retrieve all customers who have placed an order in the last 30 days.

select name as Customer_Name 
from customers 
where id in (
  select customer_id 
  from orders
  where order_date < '2025-02-01');

-- 2. Get the total amount of all orders placed by each customer.

SELECT 
    c.name AS Customer_Name,
    SUM(o.total_amount) AS Total_Orders_Amount
FROM customers c
JOIN orders o ON c.id = o.customer_id
GROUP BY c.id, c.name;


-- 3. Update the price of Product C to 45.00.
UPDATE products
SET price = 45.00
WHERE name = 'Refrigerator';

-- 4. Add a new column discount to the products table.

alter table products
add column discount int;

-- 5. Retrieve the top 3 products with the highest price.
select name, price
from products
order by price desc limit 3;


-- 6. Get the names of customers who have ordered Product A.
SELECT c.name AS Customer_Name
FROM customers c
JOIN orders o ON c.id = o.customer_id
JOIN products p ON p.product_id = o.product_id
WHERE p.name = 'Refrigerator';


-- 7. Join the orders and customers tables to
-- retrieve the customer's name and order date
-- for each order.

SELECT c.name AS Customer_Name, o.order_date
FROM customers c
JOIN orders o ON c.id = o.customer_id;

-- 8. Retrieve the orders with a 
-- total amount greater than 150.00.

SELECT *
FROM orders
WHERE total_amount > 150.00;


-- 9. Normalize the database by creating a separate table 
-- for order items and updating the orders table
-- to reference the order_items table.

-- Created the order_items table

-- 10. Retrieve the average total of all orders.
SELECT AVG(total_amount) AS Average_Order_Total
FROM orders;