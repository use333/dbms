# Q3C — SQL Answers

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

### Q3C-1 — Stored Procedure: Add a Menu Item

**Question:** Create a stored procedure that accepts item details and inserts a new record into the `Menu` table.

```sql
DELIMITER //

CREATE PROCEDURE add_menu(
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

### Q3C-2 — Most Expensive and Cheapest Menu Items

**Question:** Retrieve the item name and price of the **most expensive** and **cheapest** items on the menu.

```sql
SELECT item_name, price
FROM Menu
WHERE price = (SELECT MAX(price) FROM Menu)
   OR price = (SELECT MIN(price) FROM Menu);
```

---

### Q3C-3 — Total Items per Category

**Question:** Display each category along with the total number of menu items in it.

```sql
SELECT
    category,
    COUNT(*) AS total_items
FROM Menu
GROUP BY category;
```

---

### Q3C-4 — Average Total Quantity Across All Orders

**Question:** Find the average total quantity of items ordered per order (i.e., average of each order's total quantity).

```sql
SELECT AVG(total_items)
FROM (
    SELECT SUM(quantity) AS total_items
    FROM OrderItems
    GROUP BY order_id
) AS temp;
```

---

### Q3C-5 — Items in a Specific Order

**Question:** Retrieve the names of all menu items that are part of **order_id = 1**.

```sql
SELECT m.item_name
FROM Menu m
JOIN OrderItems oi ON m.item_id = oi.item_id
WHERE oi.order_id = 1;
```

---

### Q3C-6 — Customers with More Than 3 Orders

**Question:** List each `customer_id` and their total order count, but only for customers who have placed **more than 3 orders**.

```sql
SELECT
    customer_id,
    COUNT(*) AS total_orders
FROM Orders
GROUP BY customer_id
HAVING COUNT(*) > 3;
```

---

### Q3C-7 — Items with Average Unit Price Above 200

**Question:** Find all items whose average `unit_price` across all orders is **greater than 200**. Display the `item_id` and average price.

```sql
SELECT
    item_id,
    AVG(unit_price) AS avg_price
FROM OrderItems
GROUP BY item_id
HAVING AVG(unit_price) > 200;
```
