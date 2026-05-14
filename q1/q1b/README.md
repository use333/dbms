# Q1B — SQL Answers

## 🗄️ Table Creation

```sql
CREATE TABLE Students (
    student_id    INT PRIMARY KEY,
    name          VARCHAR(50),
    date_of_birth DATE,
    gender        VARCHAR(10),
    class_id      INT
);

CREATE TABLE Classes (
    class_id   INT PRIMARY KEY,
    class_name VARCHAR(30),
    teacher_id INT
);

CREATE TABLE Subjects (
    subject_id   INT PRIMARY KEY,
    subject_name VARCHAR(30)
);

CREATE TABLE Teachers (
    teacher_id INT PRIMARY KEY,
    name       VARCHAR(50),
    subject_id INT
);

CREATE TABLE Marks (
    exam_id    INT,
    student_id INT,
    class_id   INT,
    subject_id INT,
    exam_name  VARCHAR(30),
    marks      INT
);

CREATE TABLE Attendance (
    student_id        INT,
    month_name        VARCHAR(20),
    no_of_days_present INT
);
```

---

## ❓ Questions & Answers

---

### Q1B-1 — Create a Function: Absent Days

**Question:** Create a function that takes the number of days present (out of 30) and returns the number of days absent.

```sql
DELIMITER //

CREATE FUNCTION absent_days(days_present INT)
RETURNS INT
DETERMINISTIC
BEGIN
    RETURN 30 - days_present;
END //

DELIMITER ;
```

---

### Q1B-2 — Students from 'SE' Class with Marks > 20

**Question:** Find the distinct names of students who belong to class **'SE'** and have scored more than **20 marks**.

```sql
SELECT DISTINCT s.name
FROM Students s
JOIN Classes c ON s.class_id   = c.class_id
JOIN Marks   m ON s.student_id = m.student_id
WHERE c.class_name = 'SE'
  AND m.marks > 20;
```

---

### Q1B-3 — Students Whose Name Has 'a' as Second Letter

**Question:** Retrieve all details of students whose name has **'a'** as the second character.

```sql
SELECT *
FROM Students
WHERE name LIKE '_a%';
```

---

### Q1B-4 — Average Attendance of 'SE' Class in March

**Question:** Calculate the average attendance percentage of students in class **'SE'** for the month of **'March'** (assuming 31 days in the month).

```sql
SELECT AVG((no_of_days_present / 31) * 100) AS avg_attendance
FROM Attendance a
JOIN Students s ON a.student_id = s.student_id
JOIN Classes  c ON s.class_id   = c.class_id
WHERE c.class_name  = 'SE'
  AND a.month_name  = 'March';
```

---

### Q1B-5 — Students Who Scored Less Than 10

**Question:** Find the distinct names of all students who have scored **less than 10 marks** in any subject.

```sql
SELECT DISTINCT s.name
FROM Students s
JOIN Marks m ON s.student_id = m.student_id
WHERE m.marks < 10;
```

---

### Q1B-6 — Total Midterm Marks for 'SE' Students

**Question:** Display the total marks scored by each student of class **'SE'** in the **'Midterm'** exam.

```sql
SELECT
    s.name,
    SUM(m.marks) AS total_marks
FROM Students s
JOIN Classes c ON s.class_id   = c.class_id
JOIN Marks   m ON s.student_id = m.student_id
WHERE c.class_name = 'SE'
  AND m.exam_name  = 'Midterm'
GROUP BY s.name;
```

---

### Q1B-7 — Cursor Procedure: Print All Student Names

**Question:** Create a stored procedure that uses a **cursor** to iterate through all student names and print each one with the message `'<name> is my name'`.

```sql
DELIMITER //

CREATE PROCEDURE c1()
BEGIN
    DECLARE done  INT DEFAULT 0;
    DECLARE vname VARCHAR(50);

    DECLARE cs CURSOR FOR
        SELECT name FROM Students;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN cs;

    loop1: LOOP
        FETCH cs INTO vname;
        IF done = 1 THEN
            LEAVE loop1;
        END IF;
        SELECT CONCAT(vname, ' is my name');
    END LOOP;

    CLOSE cs;
END //

DELIMITER ;
```
