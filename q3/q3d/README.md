# Q3D — SQL Answers

## 🗄️ Table Creation

```sql
CREATE TABLE Menu (
    item_id   INT PRIMARY KEY,
    item_name VARCHAR(50),
    category  VARCHAR(30),
    price     FLOAT
);

CREATE TABLE Customers (
    customer_id    INT PRIMARY KEY,
    name           VARCHAR(50),
    contact_number VARCHAR(15)
);

CREATE TABLE Orders (
    order_id        INT PRIMARY KEY,
    customer_id     INT,
    order_date_time DATETIME
);

CREATE TABLE OrderItems (
    order_id   INT,
    item_id    INT,
    quantity   INT,
    unit_price FLOAT
);
```

---

## ❓ Questions & Answers

---

### Q3D-1 — Customers Whose Name Contains 'an'

**Question:** Retrieve all details of customers whose name contains the substring **'an'**.

```sql
SELECT *
FROM Customers
WHERE name LIKE '%an%';
```

---

### Q3D-2 — Fetch a Specific Customer by ID

**Question:** Retrieve all details of the customer with **customer_id = 1**.

```sql
SELECT *
FROM Customers
WHERE customer_id = 1;
```

---

### Q3D-3 — Trigger: Backup Customer Before Delete

**Question:** Create a trigger that fires **before** deleting a customer record and saves it into a backup table.

```sql
-- Backup table (create this first)
CREATE TABLE Customer_Backup (
    customer_id    INT,
    name           VARCHAR(50),
    contact_number VARCHAR(15)
);

-- Trigger
DELIMITER //

CREATE TRIGGER backup_customer
BEFORE DELETE ON Customers
FOR EACH ROW
BEGIN
    INSERT INTO Customer_Backup
    VALUES (OLD.customer_id, OLD.name, OLD.contact_number);
END //

DELIMITER ;
```

---

### Q3D-4 — Stored Procedure: Add a Menu Item

**Question:** Create a stored procedure that accepts item details and inserts a new record into the `Menu` table.

```sql
DELIMITER //

CREATE PROCEDURE add_item(
    IN iid   INT,
    IN iname VARCHAR(50),
    IN cat   VARCHAR(30),
    IN pr    FLOAT
)
BEGIN
    INSERT INTO Menu
    VALUES (iid, iname, cat, pr);
END //

DELIMITER ;
```

---

### Q3D-5 — Total Quantity Sold per Menu Item

**Question:** Display each menu item's name along with the total quantity sold across all orders.

```sql
SELECT
    m.item_name,
    SUM(oi.quantity) AS total_quantity
FROM Menu m
JOIN OrderItems oi ON m.item_id = oi.item_id
GROUP BY m.item_name;
```

---

### Q3D-6 — Customers Whose Total Spend Exceeds 1000

**Question:** List each `customer_id` and their total amount spent, but only for customers whose total bill exceeds **1000**.

```sql
SELECT
    o.customer_id,
    SUM(oi.quantity * oi.unit_price) AS total_amount
FROM Orders o
JOIN OrderItems oi ON o.order_id = oi.order_id
GROUP BY o.customer_id
HAVING SUM(oi.quantity * oi.unit_price) > 1000;
```

---

### Q3D-7 — Average Price of All Menu Items

**Question:** Calculate the average price of all items on the menu.

```sql
SELECT AVG(price) AS avg_price
FROM Menu;
```
