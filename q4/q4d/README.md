# Q4D — SQL Answers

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

### Q4D-1 - Function: Check if Product is In Stock

**Question:** Create a function that accepts a product_id and returns 'OUT OF STOCK' if total inventory is 0, otherwise 'IN STOCK'.

```sql
DELIMITER //

CREATE FUNCTION out_of_stock(pid INT)
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
    DECLARE total INT;

    SELECT SUM(quantity_in_stock)
    INTO   total
    FROM   Inventory
    WHERE  product_id = pid;

    IF total = 0 THEN
        RETURN 'OUT OF STOCK';
    ELSE
        RETURN 'IN STOCK';
    END IF;
END //

DELIMITER ;
```

---

### Q4D-2 - Order IDs with Tracking Numbers

**Question:** Retrieve each order_id along with its shipment tracking number.

```sql
SELECT
    o.order_id,
    s.tracking_number
FROM Orders o
JOIN Shipments s ON o.order_id = s.order_id;
```

---

### Q4D-3 - Products in Washing Machines Category OR Priced Above 900

**Question:** Retrieve all product records that either belong to the 'Washing Machines' category or have a price greater than 900. Remove duplicates.

```sql
SELECT *
FROM Products p
JOIN Categories c ON p.category_id = c.category_id
WHERE c.category_name = 'Washing Machines'

UNION

SELECT *
FROM Products
WHERE price > 900;
```

---

### Q4D-4 - Products in the Refrigerators Category

**Question:** Retrieve all product details for items that belong to the 'Refrigerators' category.

```sql
SELECT *
FROM Products p
JOIN Categories c ON p.category_id = c.category_id
WHERE c.category_name = 'Refrigerators';
```

---

### Q4D-5 - Total Number of Orders

**Question:** Find the total number of orders placed in the system.

```sql
SELECT COUNT(*) AS total_orders
FROM Orders;
```

---

### Q4D-6 - Cursor Procedure: Print Product Name and Price

**Question:** Create a stored procedure that uses a cursor to iterate through all products and print each product name and price.

```sql
DELIMITER //

CREATE PROCEDURE cursor_products()
BEGIN
    DECLARE done  INT          DEFAULT 0;
    DECLARE pname VARCHAR(50);
    DECLARE pr    FLOAT;

    DECLARE cs CURSOR FOR
        SELECT name, price FROM Products;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN cs;

    loop1: LOOP
        FETCH cs INTO pname, pr;
        IF done = 1 THEN
            LEAVE loop1;
        END IF;
        SELECT pname, pr;
    END LOOP;

    CLOSE cs;
END //

DELIMITER ;
```

---

### Q4D-7 - Most Expensive and Cheapest Product Prices

**Question:** Retrieve the maximum and minimum prices from the Products table.

```sql
SELECT
    MAX(price) AS max_price,
    MIN(price) AS min_price
FROM Products;
```
