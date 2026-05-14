# Q2C — SQL Answers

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

### Q2C-1 — User with the Highest Total Steps

**Question:** Find the `user_id` and total step count of the user who has walked the **most steps overall**. Return only the top result.

```sql
SELECT
    user_id,
    SUM(step_count) AS total_steps
FROM Steps
GROUP BY user_id
ORDER BY total_steps DESC
LIMIT 1;
```

---

### Q2C-2 — Users with 'Weight Loss' Goal

**Question:** Retrieve all details of users whose fitness goal is **'Weight Loss'**.

```sql
SELECT u.*
FROM Users u
JOIN Goals g ON u.goal_id = g.goal_id
WHERE g.goal_type = 'Weight Loss';
```

---

### Q2C-3 — Average Workout Duration per Workout Type

**Question:** Calculate the average duration (in minutes) for each workout type.

```sql
SELECT
    workout_type,
    AVG(duration_in_minutes) AS avg_duration
FROM Workouts
GROUP BY workout_type;
```

---

### Q2C-4 — Stored Function: Total Steps in a Date Range

**Question:** Create a function that accepts a `user_id`, a start date, and an end date, and returns the total step count for that user within the given date range.

```sql
DELIMITER //

CREATE FUNCTION total_steps(
    userid INT,
    stdate DATE,
    enddate DATE
)
RETURNS INT
DETERMINISTIC
BEGIN
    DECLARE total INT;

    SELECT SUM(step_count)
    INTO   total
    FROM   Steps
    WHERE  user_id      = userid
      AND  tracking_date BETWEEN stdate AND enddate;

    RETURN total;
END //

DELIMITER ;
```

---

### Q2C-5 — Workouts Longer Than 60 Minutes

**Question:** Retrieve all workout records where the duration exceeds **60 minutes**.

```sql
SELECT *
FROM Workouts
WHERE duration_in_minutes > 60;
```

---

### Q2C-6 — Workout Times for a Specific User on a Specific Date

**Question:** Retrieve the `workout_type`, `start_time`, and `end_time` for user **101** on **2024-03-01**.

```sql
SELECT
    workout_type,
    start_time,
    end_time
FROM Workouts
WHERE user_id     = 101
  AND workout_date = '2024-03-01';
```

---

### Q2C-7 — Users Registered After 2024-01-01

**Question:** Retrieve all details of users who registered **after January 1, 2024**.

```sql
SELECT *
FROM Users
WHERE registration_date > '2024-01-01';
```
