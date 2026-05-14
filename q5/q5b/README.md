# Q5B — SQL Answers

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

### Q5B-1 - Doctors Ordered by Specialty

**Question:** Retrieve all doctors ordered by specialty in ascending order.

```sql
SELECT *
FROM Doctors
ORDER BY Specialty ASC;
```

---

### Q5B-2 - Total Doctors per Department

**Question:** Display the total number of doctors in each department.

```sql
SELECT
    DepartmentID,
    COUNT(*) AS total_doctors
FROM Doctors
GROUP BY DepartmentID;
```

---

### Q5B-3 - Total Appointments per Doctor

**Question:** Display the total number of appointments each doctor has.

```sql
SELECT
    DoctorID,
    COUNT(*) AS total_appointments
FROM Appointments
GROUP BY DoctorID;
```

---

### Q5B-4 - Create a View: Patient Appointments

**Question:** Create a view that shows each patient's name along with their appointment date.

```sql
CREATE VIEW patient_appointments AS
SELECT
    p.PatientName,
    a.Appointment_Date
FROM Patients p
JOIN Appointments a ON p.PatientID = a.PatientID;
```

---

### Q5B-5 - Trigger: Prevent Duplicate Appointments

**Question:** Create a trigger that fires BEFORE inserting into Appointments and raises an error if the same patient already has an appointment with the same doctor on the same date.

```sql
DELIMITER //

CREATE TRIGGER prevent_duplicate_appointments
BEFORE INSERT ON Appointments
FOR EACH ROW
BEGIN
    IF EXISTS (
        SELECT *
        FROM Appointments
        WHERE PatientID        = NEW.PatientID
          AND DoctorID         = NEW.DoctorID
          AND Appointment_Date = NEW.Appointment_Date
    ) THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Duplicate appointment not allowed';
    END IF;
END //

DELIMITER ;
```

---

### Q5B-6 - Patients Whose Name Starts with 'A'

**Question:** Retrieve all patients whose name begins with the letter 'A'.

```sql
SELECT *
FROM Patients
WHERE PatientName LIKE 'A%';
```

---

### Q5B-7 - Total Number of Patients

**Question:** Display the total count of patients registered in the system.

```sql
SELECT COUNT(*) AS total_patients
FROM Patients;
```
