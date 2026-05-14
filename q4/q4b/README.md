# Q4B — SQL Answers

## 🗄️ Table Creation

```sql
CREATE TABLE Products (
    product_id  INT PRIMARY KEY,
    name        VARCHAR(50),
    description VARCHAR(100),
    price       FLOAT,
    category_id INT
);

CREATE TABLE Categories (
    category_id   INT PRIMARY KEY,
    category_name VARCHAR(50)
);

CREATE TABLE Inventory (
    inventory_id      INT PRIMARY KEY,
    product_id        INT,
    warehouse_id      INT,
    quantity_in_stock INT,
    last_stock_update DATE
);

CREATE TABLE Warehouses (
    warehouse_id   INT PRIMARY KEY,
    warehouse_name VARCHAR(50),
    address        VARCHAR(100)
);

CREATE TABLE Orders (
    order_id         INT PRIMARY KEY,
    customer_id      INT,
    order_date       DATE,
    shipping_address VARCHAR(100),
    order_status     VARCHAR(30)
);

CREATE TABLE Shipments (
    shipment_id      INT PRIMARY KEY,
    order_id         INT,
    shipping_carrier VARCHAR(50),
    tracking_number  VARCHAR(50),
    shipment_date    DATE
);
```

---

## Questions and Answers

---

### Q4B-1 - Total Stock per Product

**Question:** Find the total quantity in stock for each product across all warehouses.

```sql
SELECT
    product_id,
    SUM(quantity_in_stock) AS total_stock
FROM Inventory
GROUP BY product_id;
```

---

### Q4B-2 - Average Price per Category

**Question:** Display each category name along with the average price of products in it.

```sql
SELECT
    c.category_name,
    AVG(p.price) AS avg_price
FROM Categories c
JOIN Products p ON c.category_id = p.category_id
GROUP BY c.category_name;
```

---

### Q4B-3 - Products in Refrigerators Category OR Priced Above 1000

**Question:** Retrieve all product records that either belong to the 'Refrigerators' category or have a price greater than 1000. Remove duplicates.

```sql
SELECT *
FROM Products p
JOIN Categories c ON p.category_id = c.category_id
WHERE c.category_name = 'Refrigerators'

UNION

SELECT *
FROM Products
WHERE price > 1000;
```

---

### Q4B-4 - Cursor Procedure: Print Product Name and Stock

**Question:** Create a stored procedure that uses a cursor to iterate through each product name and total stock, printing them one by one.

```sql
DELIMITER //

CREATE PROCEDURE cursor_stock()
BEGIN
    DECLARE done  INT          DEFAULT 0;
    DECLARE pname VARCHAR(50);
    DECLARE stock INT;

    DECLARE cs CURSOR FOR
        SELECT p.name, SUM(i.quantity_in_stock)
        FROM Products p
        JOIN Inventory i ON p.product_id = i.product_id
        GROUP BY p.name;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN cs;

    loop1: LOOP
        FETCH cs INTO pname, stock;
        IF done = 1 THEN
            LEAVE loop1;
        END IF;
        SELECT pname, stock;
    END LOOP;

    CLOSE cs;
END //

DELIMITER ;
```

---

### Q4B-5 - Warehouses with Total Stock Below 50

**Question:** List each warehouse_id and its total stock, but only for warehouses whose total stock is less than 50.

```sql
SELECT
    warehouse_id,
    SUM(quantity_in_stock) AS total_stock
FROM Inventory
GROUP BY warehouse_id
HAVING SUM(quantity_in_stock) < 50;
```

---

### Q4B-6 - Create a View: Recent Orders

**Question:** Create a view that shows all orders placed after 2026-01-01.

```sql
CREATE VIEW recent_orders AS
SELECT *
FROM Orders
WHERE order_date > '2026-01-01';
```

---

### Q4B-7 - Function: Get Category Name by ID

**Question:** Create a function that accepts a category_id and returns the corresponding category name.

```sql
DELIMITER //

CREATE FUNCTION get_category(cid INT)
RETURNS VARCHAR(50)
DETERMINISTIC
BEGIN
    DECLARE cname VARCHAR(50);

    SELECT category_name
    INTO   cname
    FROM   Categories
    WHERE  category_id = cid;

    RETURN cname;
END //

DELIMITER ;
```
