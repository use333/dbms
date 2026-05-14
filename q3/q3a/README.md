# Q3A — SQL Answers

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

### Q3A-1 — Total Sales per Category

**Question:** Calculate the total sales revenue for each menu category (quantity × unit price).

```sql
SELECT
    m.category,
    SUM(oi.quantity * oi.unit_price) AS total_sales
FROM Menu m
JOIN OrderItems oi ON m.item_id = oi.item_id
GROUP BY m.category;
```

---

### Q3A-2 — Stored Procedure: Fetch Order by ID

**Question:** Create a stored procedure that accepts an `order_id` and returns the full order record.

```sql
DELIMITER //

CREATE PROCEDURE order_details(IN oid INT)
BEGIN
    SELECT *
    FROM Orders
    WHERE order_id = oid;
END //

DELIMITER ;
```

---

### Q3A-3 — Order IDs with Customer Names

**Question:** Retrieve each `order_id` along with the name of the customer who placed it.

```sql
SELECT
    o.order_id,
    c.name
FROM Orders o
JOIN Customers c ON o.customer_id = c.customer_id;
```

---

### Q3A-4 — Menu Items Never Ordered

**Question:** Retrieve all menu items that have **never appeared** in any order.

```sql
SELECT *
FROM Menu
WHERE item_id NOT IN (
    SELECT item_id
    FROM OrderItems
);
```

---

### Q3A-5 — Create a View: Top 3 Selling Items

**Question:** Create a view that shows the **top 3** menu items by total quantity sold.

```sql
CREATE VIEW top_selling_items AS
SELECT
    m.item_name,
    SUM(oi.quantity) AS total_sold
FROM Menu m
JOIN OrderItems oi ON m.item_id = oi.item_id
GROUP BY m.item_name
ORDER BY total_sold DESC
LIMIT 3;
```

---

### Q3A-6 — Orders Placed Today

**Question:** Retrieve all orders placed on **today's date**.

```sql
SELECT *
FROM Orders
WHERE DATE(order_date_time) = CURDATE();
```

---

### Q3A-7 — Cursor Procedure: Print Total per Order

**Question:** Create a stored procedure that uses a **cursor** to iterate through each order's total sales value (quantity × unit price) and print it one by one.

```sql
DELIMITER //

CREATE PROCEDURE sales_summary()
BEGIN
    DECLARE done  INT   DEFAULT 0;
    DECLARE total FLOAT;

    DECLARE cs CURSOR FOR
        SELECT SUM(quantity * unit_price)
        FROM OrderItems
        GROUP BY order_id;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN cs;

    loop1: LOOP
        FETCH cs INTO total;
        IF done = 1 THEN
            LEAVE loop1;
        END IF;
        SELECT total;
    END LOOP;

    CLOSE cs;
END //

DELIMITER ;
```
