# Q2D — SQL Answers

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

### Q2D-1 — Distinct Users Who Worked Out on a Specific Date

**Question:** Find the distinct `user_id`s of all users who had a workout on **2024-03-01**.

```sql
SELECT DISTINCT user_id
FROM Workouts
WHERE workout_date = '2024-03-01';
```

---

### Q2D-2 — Step Records for a Specific User

**Question:** Retrieve all step-tracking records for user **101**.

```sql
SELECT *
FROM Steps
WHERE user_id = 101;
```

---

### Q2D-3 — Users Registered in the Last 1 Month

**Question:** Retrieve all details of users who registered **within the last 1 month** from today.

```sql
SELECT *
FROM Users
WHERE registration_date >= DATE_SUB(CURDATE(), INTERVAL 1 MONTH);
```

---

### Q2D-4 — Create a View: User Workout Summary

**Question:** Create a view that shows each user's name, workout type, and duration for every workout they have done.

```sql
CREATE VIEW user_workout_summary AS
SELECT
    u.name,
    w.workout_type,
    w.duration_in_minutes
FROM Users u
JOIN Workouts w ON u.user_id = w.user_id;
```

---

### Q2D-5 — Cursor Procedure: Print All User Names

**Question:** Create a stored procedure that uses a **cursor** to iterate through all user names and print each one.

```sql
DELIMITER //

CREATE PROCEDURE cursor_users()
BEGIN
    DECLARE done  INT DEFAULT 0;
    DECLARE vname VARCHAR(50);

    DECLARE cs CURSOR FOR
        SELECT name FROM Users;

    DECLARE CONTINUE HANDLER FOR NOT FOUND
        SET done = 1;

    OPEN cs;

    loop1: LOOP
        FETCH cs INTO vname;
        IF done = 1 THEN
            LEAVE loop1;
        END IF;
        SELECT vname;
    END LOOP;

    CLOSE cs;
END //

DELIMITER ;
```

---

### Q2D-6 — Stored Procedure: Insert a Workout Record

**Question:** Create a stored procedure that accepts all required workout fields as parameters and inserts a new record into the `Workouts` table.

```sql
DELIMITER //

CREATE PROCEDURE insert_workout(
    IN wid      INT,
    IN uid      INT,
    IN wdate    DATE,
    IN wtype    VARCHAR(30),
    IN st       TIME,
    IN et       TIME,
    IN duration INT
)
BEGIN
    INSERT INTO Workouts
    VALUES (wid, uid, wdate, wtype, st, et, duration);
END //

DELIMITER ;
```

---

### Q2D-7 — Users with More Than 3 Workouts

**Question:** List each user's `user_id` and total workout count, but only for users who have completed **more than 3 workouts**.

```sql
SELECT
    user_id,
    COUNT(*) AS total_workouts
FROM Workouts
GROUP BY user_id
HAVING COUNT(*) > 3;
```
