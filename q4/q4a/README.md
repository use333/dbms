# Q4A — SQL Answers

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
    city           VARCHAR(50)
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

### Q4A-1 - Total Products per Category

**Question:** Display each category name along with the total number of products it contains.

```sql
SELECT
    c.category_name,
    COUNT(p.product_id) AS total_products
FROM Categories c
JOIN Products p ON c.category_id = p.category_id
GROUP BY c.category_name;
```

---

### Q4A-2 - Stored Procedure: Orders by Customer

**Question:** Create a stored procedure that accepts a customer_id and returns all orders placed by that customer.

```sql
DELIMITER //

CREATE PROCEDURE customer_orders(IN cid INT)
BEGIN
    SELECT *
    FROM Orders
    WHERE customer_id = cid;
END //

DELIMITER ;
```

---

### Q4A-3 - Product Names with Their Category

**Question:** Retrieve each product name along with its category name.

```sql
SELECT
    p.name,
    c.category_name
FROM Products p
JOIN Categories c ON p.category_id = c.category_id;
```

---

### Q4A-4 - Create a View: Low Stock Products

**Question:** Create a view that shows products whose total stock across all warehouses is less than 10.

```sql
CREATE VIEW low_stock AS
SELECT
    p.name,
    SUM(i.quantity_in_stock) AS total_stock
FROM Products p
JOIN Inventory i ON p.product_id = i.product_id
GROUP BY p.name
HAVING SUM(i.quantity_in_stock) < 10;
```

---

### Q4A-5 - Order Count by Status

**Question:** Display each order status along with the total number of orders having that status.

```sql
SELECT
    order_status,
    COUNT(*) AS total_orders
FROM Orders
GROUP BY order_status;
```

---

### Q4A-6 - Trigger: Prevent Negative Stock

**Question:** Create a trigger that fires BEFORE inserting into Inventory and raises an error if quantity_in_stock is negative.

```sql
DELIMITER //

CREATE TRIGGER check_stock
BEFORE INSERT ON Inventory
FOR EACH ROW
BEGIN
    IF NEW.quantity_in_stock < 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Negative stock not allowed';
    END IF;
END //

DELIMITER ;
```

---

### Q4A-7 - Warehouses in Pune

**Question:** Retrieve all details of warehouses located in the city 'Pune'.

```sql
SELECT *
FROM Warehouses
WHERE city = 'Pune';
```
