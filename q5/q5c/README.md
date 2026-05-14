# Q5C — SQL Answers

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

### Q5C-1 - Patients Older Than 65

**Question:** Retrieve all patients whose age is greater than 65 years.

```sql
SELECT *
FROM Patients
WHERE TIMESTAMPDIFF(YEAR, DOB, CURDATE()) > 65;
```

---

### Q5C-2 - Average Age of All Patients

**Question:** Calculate the average age of all patients in the system.

```sql
SELECT AVG(TIMESTAMPDIFF(YEAR, DOB, CURDATE())) AS avg_age
FROM Patients;
```

---

### Q5C-3 - Doctors with Department Names

**Question:** Retrieve each doctor's name along with their department name.

```sql
SELECT
    d.DoctorName,
    dp.DepartmentName
FROM Doctors d
JOIN Departments dp ON d.DepartmentID = dp.DepartmentID;
```

---

### Q5C-4 - Stored Procedure: Appointments by Doctor

**Question:** Create a stored procedure that accepts a doctor ID and returns all appointments for that doctor.

```sql
DELIMITER //

CREATE PROCEDURE doctor_appointments(IN did INT)
BEGIN
    SELECT *
    FROM Appointments
    WHERE DoctorID = did;
END //

DELIMITER ;
```

---

### Q5C-5 - Most Recently Born Patient

**Question:** Retrieve the details of the youngest patient (most recent date of birth).

```sql
SELECT *
FROM Patients
ORDER BY DOB DESC
LIMIT 1;
```

---

### Q5C-6 - Stored Procedure: Cursor Over Senior Patients

**Question:** Create a stored procedure using a cursor that iterates over all patients older than 60 and displays their name and phone number.

```sql
DELIMITER //

CREATE PROCEDURE senior_patients()
BEGIN
    DECLARE done   INT          DEFAULT 0;
    DECLARE pname  VARCHAR(50);
    DECLARE pphone VARCHAR(15);

    DECLARE cs CURSOR FOR
        SELECT PatientName, PhoneNumber
        FROM Patients
        WHERE TIMESTAMPDIFF(YEAR, DOB, CURDATE()) > 60;

    DECLARE CONTINUE HANDLER FOR NOT FOUND SET done = 1;

    OPEN cs;
    loop1: LOOP
        FETCH cs INTO pname, pphone;
        IF done = 1 THEN
            LEAVE loop1;
        END IF;
        SELECT pname, pphone;
    END LOOP;
    CLOSE cs;
END //

DELIMITER ;
```

---

### Q5C-7 - Appointments on a Specific Date

**Question:** Retrieve all appointments scheduled on '2024-03-01'.

```sql
SELECT *
FROM Appointments
WHERE Appointment_Date = '2024-03-01';
```
