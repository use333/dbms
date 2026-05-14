# Q1A — SQL Answers

## 🗄️ Table Creation

```sql
CREATE TABLE Students (
    student_id INT PRIMARY KEY,
    name       VARCHAR(50),
    date_of_birth DATE,
    gender     VARCHAR(10),
    class_id   INT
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
```

---

## ❓ Questions & Answers

---

### Q1A-1 — Create a View: Student Marks

**Question:** Create a view that shows each student's name, subject name, and their marks.

```sql
CREATE VIEW student_marks_view AS
SELECT
    s.student_id,
    s.name,
    sub.subject_name,
    m.marks
FROM Students s
JOIN Marks m   ON s.student_id  = m.student_id
JOIN Subjects sub ON m.subject_id = sub.subject_id;
```

---

### Q1A-2 — Stored Procedure: Average Marks by Class

**Question:** Create a stored procedure that accepts a `class_id` and returns the average marks for that class.

```sql
DELIMITER //

CREATE PROCEDURE p1(IN cid INT)
BEGIN
    SELECT AVG(marks)
    FROM Marks
    WHERE class_id = cid;
END //

DELIMITER ;
```

---

### Q1A-3 — Top Scorer in Science

**Question:** Find the student(s) who scored the highest marks in the subject **'Science'**. Display their ID, name, class name, and marks.

```sql
SELECT
    s.student_id,
    s.name,
    c.class_name,
    m.marks
FROM Students s
JOIN Classes  c   ON s.class_id   = c.class_id
JOIN Marks    m   ON s.student_id = m.student_id
JOIN Subjects sub ON m.subject_id = sub.subject_id
WHERE sub.subject_name = 'Science'
  AND m.marks = (
      SELECT MAX(marks)
      FROM Marks m2
      JOIN Subjects sub2 ON m2.subject_id = sub2.subject_id
      WHERE sub2.subject_name = 'Science'
  );
```

---

### Q1A-4 — Students Born in March

**Question:** Retrieve the name and date of birth of all students born in the month of **March**.

```sql
SELECT name, date_of_birth
FROM Students
WHERE MONTH(date_of_birth) = 3;
```

---

### Q1A-5 — Average Marks per Subject in Midterm

**Question:** Display each subject's name along with the average marks scored in the **'Midterm'** exam.

```sql
SELECT
    sub.subject_name,
    AVG(m.marks) AS avg_marks
FROM Subjects sub
JOIN Marks m ON sub.subject_id = m.subject_id
WHERE m.exam_name = 'Midterm'
GROUP BY sub.subject_name;
```

---

### Q1A-6 — Total Students per Class

**Question:** List each class name with the total number of students enrolled in it.

```sql
SELECT
    c.class_name,
    COUNT(s.student_id) AS total_students
FROM Classes c
JOIN Students s ON c.class_id = s.class_id
GROUP BY c.class_name;
```

---

### Q1A-7 — Female Students

**Question:** Retrieve all details of students whose gender is **'Female'**.

```sql
SELECT *
FROM Students
WHERE gender = 'Female';
```
