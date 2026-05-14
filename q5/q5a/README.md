# Q5A — SQL Answers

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

### Q5A-1 - Doctors by Specialty

**Question:** Retrieve all doctors whose specialty is Cardiology, Neurology, or Orthopedics.

```sql
SELECT *
FROM Doctors
WHERE Specialty IN ('Cardiology', 'Neurology', 'Orthopedics');
```

---

### Q5A-2 - Patients Ordered by Date of Birth

**Question:** Retrieve all patients ordered by date of birth in descending order.

```sql
SELECT *
FROM Patients
ORDER BY DOB DESC;
```

---

### Q5A-3 - Count Today's Appointments

**Question:** Display the total number of appointments scheduled for today.

```sql
SELECT COUNT(*) AS total_appointments
FROM Appointments
WHERE Appointment_Date = CURDATE();
```

---

### Q5A-4 - Doctors with Department Names

**Question:** Retrieve each doctor's name along with their department name.

```sql
SELECT
    d.DoctorName,
    dp.DepartmentName
FROM Doctors d
JOIN Departments dp ON d.DepartmentID = dp.DepartmentID;
```

---

### Q5A-5 - Stored Procedure: Add New Patient

**Question:** Create a stored procedure that accepts patient details and inserts a new record into the Patients table.

```sql
DELIMITER //

CREATE PROCEDURE add_patient(
    IN pid      INT,
    IN pname    VARCHAR(50),
    IN pdob     DATE,
    IN paddress VARCHAR(100),
    IN pphone   VARCHAR(15)
)
BEGIN
    INSERT INTO Patients
    VALUES (pid, pname, pdob, paddress, pphone);
END //

DELIMITER ;
```

---

### Q5A-6 - Set Default DepartmentID for Doctors

**Question:** Alter the Doctors table to set a default value of 1 for the DepartmentID column.

```sql
ALTER TABLE Doctors
ALTER DepartmentID SET DEFAULT 1;
```

---

### Q5A-7 - Trigger: Prevent Past Appointment Dates

**Question:** Create a trigger that fires BEFORE inserting into Appointments and raises an error if the appointment date is in the past.

```sql
DELIMITER //

CREATE TRIGGER check_appointment_date
BEFORE INSERT ON Appointments
FOR EACH ROW
BEGIN
    IF NEW.Appointment_Date < CURDATE() THEN
        SIGNAL SQLSTATE '45000'
            SET MESSAGE_TEXT = 'Past appointments not allowed';
    END IF;
END //

DELIMITER ;
```
