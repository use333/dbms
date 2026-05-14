# Q5D — SQL Answers

## 🗄️ Table Creation

```sql
CREATE TABLE Patients (
    PatientID   INT PRIMARY KEY,
    PatientName VARCHAR(50),
    DOB         DATE,
    Address     VARCHAR(100),
    PhoneNumber VARCHAR(15)
);

CREATE TABLE Doctors (
    DoctorID     INT PRIMARY KEY,
    DoctorName   VARCHAR(50),
    Specialty    VARCHAR(50),
    DepartmentID INT
);

CREATE TABLE Appointments (
    AppointmentID    INT PRIMARY KEY,
    PatientID        INT,
    DoctorID         INT,
    Appointment_Date DATE,
    Created_At_time  DATETIME
);

CREATE TABLE Departments (
    DepartmentID   INT PRIMARY KEY,
    DepartmentName VARCHAR(50),
    Location       VARCHAR(50)
);
```

---

## Questions and Answers

---

### Q5D-1 - Doctors in the Cardiology Department

**Question:** Retrieve all doctors who belong to the Cardiology department.

```sql
SELECT d.*
FROM Doctors d
JOIN Departments dp ON d.DepartmentID = dp.DepartmentID
WHERE dp.DepartmentName = 'Cardiology';
```

---

### Q5D-2 - Patients Aged Between 30 and 50

**Question:** Retrieve all patients whose age falls between 30 and 50 years.

```sql
SELECT *
FROM Patients
WHERE TIMESTAMPDIFF(YEAR, DOB, CURDATE()) BETWEEN 30 AND 50;
```

---

### Q5D-3 - Three Oldest Patients

**Question:** Retrieve the details of the three oldest patients.

```sql
SELECT *
FROM Patients
ORDER BY DOB ASC
LIMIT 3;
```

---

### Q5D-4 - Stored Procedure: Patient Age Groups

**Question:** Create a stored procedure that groups patients into 'Child', 'Adult', and 'Senior Citizen' categories based on age, and displays the count for each group.

```sql
DELIMITER //

CREATE PROCEDURE patient_age_groups()
BEGIN
    SELECT
        CASE
            WHEN TIMESTAMPDIFF(YEAR, DOB, CURDATE()) < 18              THEN 'Child'
            WHEN TIMESTAMPDIFF(YEAR, DOB, CURDATE()) BETWEEN 18 AND 60 THEN 'Adult'
            ELSE                                                             'Senior Citizen'
        END      AS age_group,
        COUNT(*) AS total_patients
    FROM Patients
    GROUP BY age_group;
END //

DELIMITER ;
```

---

### Q5D-5 - Create a View: Patient Details with Age

**Question:** Create a view that shows each patient's ID, name, calculated age, and phone number.

```sql
CREATE VIEW patient_view AS
SELECT
    PatientID,
    PatientName,
    TIMESTAMPDIFF(YEAR, DOB, CURDATE()) AS age,
    PhoneNumber
FROM Patients;
```

---

### Q5D-6 - Function: Total Appointments for a Patient

**Question:** Create a function that accepts a patient ID and returns the total number of appointments for that patient.

```sql
DELIMITER //

CREATE FUNCTION total_appointments(pid INT)
RETURNS INT
DETERMINISTIC
BEGIN
    DECLARE total INT;
    SELECT COUNT(*)
    INTO total
    FROM Appointments
    WHERE PatientID = pid;
    RETURN total;
END //

DELIMITER ;
```

---

### Q5D-7 - Trigger: Prevent Null Phone Numbers

**Question:** Create a trigger that fires BEFORE inserting into Patients and raises an error if the phone number is NULL.

```sql
DELIMITER //

CREATE TRIGGER check_phone
BEFORE INSERT ON Patients
FOR EACH ROW
BEGIN
    IF NEW.PhoneNumber IS NULL THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Phone number cannot be null';
    END IF;
END //

DELIMITER ;
```
