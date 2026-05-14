# Q1D — SQL Answers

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

CREATE TABLE Grades (
    grade_id   INT PRIMARY KEY,
    student_id INT,
    subject_id INT,
    exam_name  VARCHAR(30),
    marks      INT
);

CREATE TABLE Attendance (
    student_id      INT,
    attendance_date DATE,
    status          VARCHAR(20)
);
```

---

## ❓ Questions & Answers

---

### Q1D-1 — Student Names with Their Class Names

**Question:** Retrieve each student's name along with the name of the class they belong to.

```sql
SELECT
    s.name,
    c.class_name
FROM Students s
JOIN Classes c ON s.class_id = c.class_id;
```

---

### Q1D-2 — Highest Marks per Subject

**Question:** Find the highest marks scored in each subject. Display the `subject_id` and the maximum marks.

```sql
SELECT
    subject_id,
    MAX(marks) AS highest_marks
FROM Grades
GROUP BY subject_id;
```

---

### Q1D-3 — Trigger: Prevent Negative Marks

**Question:** Create a trigger that fires **before** inserting a record into the `Grades` table and raises an error if the marks value is negative.

```sql
DELIMITER //

CREATE TRIGGER check_negative_marks
BEFORE INSERT ON Grades
FOR EACH ROW
BEGIN
    IF NEW.marks < 0 THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Negative marks not allowed';
    END IF;
END //

DELIMITER ;
```

---

### Q1D-4 — Stored Procedure: Count Students in a Class

**Question:** Create a stored procedure that accepts a `class_id` as input and returns the total number of students in that class.

```sql
DELIMITER //

CREATE PROCEDURE total_students(IN cid INT)
BEGIN
    SELECT COUNT(*)
    FROM Students
    WHERE class_id = cid;
END //

DELIMITER ;
```

---

### Q1D-5 — Students with Total Marks > 80

**Question:** Display the `student_id` and total marks of students whose combined marks across all subjects exceed **80**.

```sql
SELECT
    student_id,
    SUM(marks) AS total_marks
FROM Grades
GROUP BY student_id
HAVING SUM(marks) > 80;
```

---

### Q1D-6 — Students with 'sh' in Their Name

**Question:** Retrieve all details of students whose name contains the substring **'sh'** anywhere.

```sql
SELECT *
FROM Students
WHERE name LIKE '%sh%';
```

---

### Q1D-7 — Subjects with Above-Average Mean Marks

**Question:** Find all subjects whose average marks are **higher than the overall average** marks across all subjects and exams. Display the `subject_id` and its average marks.

```sql
SELECT
    subject_id,
    AVG(marks) AS avg_marks
FROM Grades
GROUP BY subject_id
HAVING AVG(marks) > (SELECT AVG(marks) FROM Grades);
```
