# Q2B — SQL Answers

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

### Q2B-1 — Users with 'Improve Endurance' Goal Doing Running or Cycling

**Question:** Find the distinct names of users whose goal is **'Improve Endurance'** and who have performed either **'Running'** or **'Cycling'** as a workout type.

```sql
SELECT DISTINCT u.name
FROM Users u
JOIN Goals    g ON u.user_id  = g.goal_id
JOIN Workouts w ON u.user_id  = w.user_id
WHERE g.goal_type = 'Improve Endurance'
  AND (w.workout_type = 'Running'
    OR w.workout_type = 'Cycling');
```

---

### Q2B-2 — Average Step Count per User

**Question:** Calculate the average daily step count for each user.

```sql
SELECT
    user_id,
    AVG(step_count) AS avg_steps
FROM Steps
GROUP BY user_id;
```

---

### Q2B-3 — Total Number of Users

**Question:** Find the total number of registered users.

```sql
SELECT COUNT(*) AS total_users
FROM Users;
```

---

### Q2B-4 — Create a View: Most Recent Workout per User

**Question:** Create a view that shows each user's name and the date of their most recent workout.

```sql
CREATE VIEW recent_workout AS
SELECT
    u.name,
    MAX(w.workout_date) AS recent_date
FROM Users u
JOIN Workouts w ON u.user_id = w.user_id
GROUP BY u.name;
```

---

### Q2B-5 — Trigger: Validate Workout Time on Insert

**Question:** Create a trigger that fires **before** inserting into `Workouts` and raises an error if the `end_time` is less than the `start_time`.

```sql
DELIMITER //

CREATE TRIGGER t1
BEFORE INSERT ON Workouts
FOR EACH ROW
BEGIN
    IF NEW.end_time < NEW.start_time THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Invalid workout time';
    END IF;
END //

DELIMITER ;
```

---

### Q2B-6 — Users with More Than 3 Workouts

**Question:** List each user's `user_id` and total workout count, but only for users who have completed **more than 3 workouts**.

```sql
SELECT
    user_id,
    COUNT(*) AS total_workouts
FROM Workouts
GROUP BY user_id
HAVING COUNT(*) > 3;
```

---

### Q2B-7 — All Workouts on a Specific Date

**Question:** Retrieve all workout records from **2024-03-01**.

```sql
SELECT *
FROM Workouts
WHERE workout_date = '2024-03-01';
```
