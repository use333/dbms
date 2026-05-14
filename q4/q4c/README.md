# Q4C — SQL Answers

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

### Q4C-1 - Total Shipments per Carrier

**Question:** Display each shipping carrier along with the total number of shipments they have handled.

```sql
SELECT
    shipping_carrier,
    COUNT(*) AS total_shipments
FROM Shipments
GROUP BY shipping_carrier;
```

---

### Q4C-2 - All Products Sorted by Price Ascending

**Question:** Retrieve all product records sorted by price from lowest to highest.

```sql
SELECT *
FROM Products
ORDER BY price ASC;
```

---

### Q4C-3 - Trigger: Backup Product Before Delete

**Question:** Create a trigger that fires BEFORE deleting a product and saves the record into a backup table.

```sql
-- Backup table (create this first)
CREATE TABLE Product_Backup (
    product_id  INT,
    name        VARCHAR(50),
    description VARCHAR(100),
    price       FLOAT,
    category_id INT
);

-- Trigger
DELIMITER //

CREATE TRIGGER backup_product
BEFORE DELETE ON Products
FOR EACH ROW
BEGIN
    INSERT INTO Product_Backup
    VALUES (OLD.product_id, OLD.name, OLD.description, OLD.price, OLD.category_id);
END //

DELIMITER ;
```

---

### Q4C-4 - Create a View: Product Stock with Warehouse

**Question:** Create a view that shows each product name, its quantity in stock, and the warehouse it is stored in.

```sql
CREATE VIEW product_stock_view AS
SELECT
    p.name,
    i.quantity_in_stock,
    w.warehouse_name
FROM Products p
JOIN Inventory  i ON p.product_id   = i.product_id
JOIN Warehouses w ON i.warehouse_id = w.warehouse_id;
```

---

### Q4C-5 - Orders on a Specific Date

**Question:** Retrieve all orders placed on 2026-01-01.

```sql
SELECT *
FROM Orders
WHERE order_date = '2026-01-01';
```

---

### Q4C-6 - Stored Procedure: Add a Product

**Question:** Create a stored procedure that accepts product details and inserts a new record into the Products table.

```sql
DELIMITER //

CREATE PROCEDURE add_product(
    IN pid     INT,
    IN pname   VARCHAR(50),
    IN descrip VARCHAR(100),
    IN pr      FLOAT,
    IN cid     INT
)
BEGIN
    INSERT INTO Products
    VALUES (pid, pname, descrip, pr, cid);
END //

DELIMITER ;
```

---

### Q4C-7 - Orders Shipping to Pune

**Question:** Retrieve all orders whose shipping address contains 'Pune'.

```sql
SELECT *
FROM Orders
WHERE shipping_address LIKE '%Pune%';
```
