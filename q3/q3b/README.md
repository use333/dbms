# Q3B — SQL Answers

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

### Q3B-1 — Total Price per Item in a Specific Order

**Question:** For **order_id = 1**, display each item and its total price (quantity × unit price).

```sql
SELECT
    item_id,
    quantity * unit_price AS total_price
FROM OrderItems
WHERE order_id = 1;
```

---

### Q3B-2 — Customers Who Have Placed Orders

**Question:** Retrieve the distinct names of customers who have placed at least one order.

```sql
SELECT DISTINCT c.name
FROM Customers c
JOIN Orders o ON c.customer_id = o.customer_id;
```

---

### Q3B-3 — Total Number of Customers

**Question:** Find the total number of customers registered in the system.

```sql
SELECT COUNT(*) AS total_customers
FROM Customers;
```

---

### Q3B-4 — Customers Who Ordered Pizza or Burgers

**Question:** Retrieve the distinct names of customers who have ordered items from either the **'Pizza'** or **'Burgers'** category.

```sql
SELECT DISTINCT c.name
FROM Customers  c
JOIN Orders     o  ON c.customer_id = o.customer_id
JOIN OrderItems oi ON o.order_id    = oi.order_id
JOIN Menu       m  ON oi.item_id    = m.item_id
WHERE m.category IN ('Pizza', 'Burgers');
```

---

### Q3B-5 — Menu Items Never Ordered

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

### Q3B-6 — Function: Check if Item Belongs to a Category

**Question:** Create a function that takes an item name and a category, and returns **'YES'** if that item exists in the given category, otherwise **'NO'**.

```sql
DELIMITER //

CREATE FUNCTION check_category(
    iname VARCHAR(50),
    cat   VARCHAR(30)
)
RETURNS VARCHAR(20)
DETERMINISTIC
BEGIN
    DECLARE cnt INT;

    SELECT COUNT(*)
    INTO   cnt
    FROM   Menu
    WHERE  item_name = iname
      AND  category  = cat;

    IF cnt > 0 THEN
        RETURN 'YES';
    ELSE
        RETURN 'NO';
    END IF;
END //

DELIMITER ;
```

---

### Q3B-7 — Trigger: Prevent Negative Price on Menu Insert

**Question:** Create a trigger that fires **before** inserting a record into `Menu` and raises an error if the price is negative.

```sql
DELIMITER //

CREATE TRIGGER check_price
BEFORE INSERT ON Menu
FOR EACH ROW
BEGIN
    IF NEW.price < 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Negative price not allowed';
    END IF;
END //

DELIMITER ;
```
