# Q2A — SQL Answers

## 🗄️ Table Creation

```sql
CREATE TABLE Users (
    user_id           INT PRIMARY KEY,
    name              VARCHAR(50),
    email             VARCHAR(50),
    registration_date DATE,
    goal_id           INT
);

CREATE TABLE Goals (
    goal_id   INT PRIMARY KEY,
    goal_type VARCHAR(50)
);

CREATE TABLE Users_Goal (
    user_id   INT,
    goal_id   INT,
    goal_type VARCHAR(50)
);

CREATE TABLE Workouts (
    workout_id          INT PRIMARY KEY,
    user_id             INT,
    workout_date        DATE,
    workout_type        VARCHAR(30),
    start_time          TIME,
    end_time            TIME,
    duration_in_minutes INT
);

CREATE TABLE WorkoutDetails (
    workout_id    INT,
    exercise_name VARCHAR(50),
    sets          INT,
    repetitions   INT,
    weight        INT
);

CREATE TABLE Steps (
    step_id       INT PRIMARY KEY,
    user_id       INT,
    tracking_date DATE,
    step_count    INT
);
```

---

## ❓ Questions & Answers

---

### Q2A-1 — Total Workout Duration per User on a Specific Date

**Question:** Find the total workout duration (in minutes) for each user on **2024-03-01**.

```sql
SELECT
    user_id,
    SUM(duration_in_minutes) AS total_duration
FROM Workouts
WHERE workout_date = '2024-03-01'
GROUP BY user_id;
```

---

### Q2A-2 — Stored Procedure: Workouts in a Date Range

**Question:** Create a stored procedure that accepts a `user_id`, a start date, and an end date, and returns all workout records for that user within that date range.

```sql
DELIMITER //

CREATE PROCEDURE p1(
    IN userid  INT,
    IN stdate  DATE,
    IN enddate DATE
)
BEGIN
    SELECT *
    FROM Workouts
    WHERE user_id      = userid
      AND workout_date BETWEEN stdate AND enddate;
END //

DELIMITER ;
```

---

### Q2A-3 — Total Workouts per User

**Question:** Display each user's name along with the total number of workouts they have completed.

```sql
SELECT
    u.name,
    COUNT(w.workout_id) AS total_workouts
FROM Users u
JOIN Workouts w ON u.user_id = w.user_id
GROUP BY u.name;
```

---

### Q2A-4 — Create a View: Workout Summary

**Question:** Create a view that shows each user's name, workout type, and total duration spent on that workout type.

```sql
CREATE VIEW workout_summary AS
SELECT
    u.name,
    w.workout_type,
    SUM(w.duration_in_minutes) AS total_duration
FROM Users u
JOIN Workouts w ON u.user_id = w.user_id
GROUP BY u.name, w.workout_type;
```

---

### Q2A-5 — Users with 'Weight Loss' Goal

**Question:** Retrieve all details of users whose fitness goal is **'Weight Loss'**.

```sql
SELECT u.*
FROM Users u
JOIN Goals g ON u.goal_id = g.goal_id
WHERE g.goal_type = 'Weight Loss';
```

---

### Q2A-6 — Trigger: Prevent Invalid Workout Time

**Question:** Create a trigger that fires **before** inserting a workout record and raises an error if the `end_time` is earlier than the `start_time`.

```sql
DELIMITER //

CREATE TRIGGER check_workout_time
BEFORE INSERT ON Workouts
FOR EACH ROW
BEGIN
    IF NEW.end_time < NEW.start_time THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'End time cannot be earlier than start time';
    END IF;
END //

DELIMITER ;
```

---

### Q2A-7 — Users with Gmail Addresses

**Question:** Retrieve all details of users whose email address contains **'gmail'**.

```sql
SELECT *
FROM Users
WHERE email LIKE '%gmail%';
```
