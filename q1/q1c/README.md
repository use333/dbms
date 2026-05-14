# Q1C — SQL Answers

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

### Q1C-1 — Create a View: Attendance Summary

**Question:** Create a view that summarizes attendance for each student — showing total days recorded and the number of days they were **'Present'**.

```sql
CREATE VIEW attendance_summary AS
SELECT
    student_id,
    COUNT(*)                  AS total_days,
    SUM(status = 'Present')   AS present_days
FROM Attendance
GROUP BY student_id;
```

---

### Q1C-2 — Total Students per Class ID

**Question:** Display each `class_id` along with the total number of students in that class.

```sql
SELECT
    class_id,
    COUNT(student_id) AS total_students
FROM Students
GROUP BY class_id;
```

---

### Q1C-3 — Students Whose Name Starts with 'D'

**Question:** Retrieve the `student_id` and `name` of all students whose name begins with the letter **'D'**.

```sql
SELECT student_id, name
FROM Students
WHERE name LIKE 'D%';
```

---

### Q1C-4 — Count Total Subjects

**Question:** Find the total number of subjects available in the **Subjects** table.

```sql
SELECT COUNT(*) AS total_subjects
FROM Subjects;
```

---

### Q1C-5 — Trigger: Log Class Change

**Question:** Create a trigger that logs a student's class change (old class → new class) into a history table **after** the `Students` record is updated.

```sql
-- History table (create this first)
CREATE TABLE Student_Class_History (
    id           INT PRIMARY KEY AUTO_INCREMENT,
    student_name VARCHAR(50),
    old_class_id INT,
    new_class_id INT,
    changed_at   TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Trigger
DELIMITER //

CREATE TRIGGER t1
AFTER UPDATE ON Students
FOR EACH ROW
BEGIN
    IF OLD.class_id <> NEW.class_id THEN
        INSERT INTO Student_Class_History
            (student_name, old_class_id, new_class_id)
        VALUES
            (OLD.name, OLD.class_id, NEW.class_id);
    END IF;
END //

DELIMITER ;
```

---

### Q1C-6 — Top 3 Scorers in Midterm

**Question:** Retrieve the top **3** records from the **Grades** table for the **'Midterm'** exam, sorted by marks in descending order.

```sql
SELECT *
FROM Grades
WHERE exam_name = 'Midterm'
ORDER BY marks DESC
LIMIT 3;
```

---

### Q1C-7 — All Students Sorted by Name

**Question:** Display all student records sorted alphabetically by name in **ascending** order.

```sql
SELECT *
FROM Students
ORDER BY name ASC;
```
