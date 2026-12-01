<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/readme/header-dark.svg">
  <img src=".github/readme/header-light.svg" width="100%" alt="Project header">
</picture>

<sub><a href="#overview">Overview</a> · <a href="#data-model">Data model</a> · <a href="#stored-procedures">Procedures</a> · <a href="#triggers">Triggers</a> · <a href="#project-structure">Structure</a> · <a href="#how-to-test">How to test</a></sub>

</div>

## Overview

A SQL Server database that simulates a real hospital environment. It covers the relational design (patients, doctors, appointments, admissions, billing and more), business logic automated with stored procedures, and triggers that keep rooms, bills and appointments consistent.

## Data model

<img src="ERD_Hospital.png" width="100%" alt="Hospital database ERD">

13 core tables:

| Area | Tables |
| --- | --- |
| People and departments | `Patients`, `Doctors`, `Staff`, `Departments` |
| Visits | `Appointments`, `Admissions`, `Rooms` |
| Billing | `Bills`, `Insurance` |
| Clinical | `Medications`, `Prescriptions`, `PrescriptionDetails`, `Tests` |

Full documentation with the ERD and query results: [Hospital_DB_Documentation_Complete.pdf](Hospital_DB_Documentation_Complete.pdf).

## Stored procedures

| Procedure | Purpose |
| --- | --- |
| `AddAppointment` | Inserts an appointment after validation |
| `GetPatientBills` | Returns all bills for a given patient |
| `GetAvailableRoomsByType` | Lists available rooms by room type |

## Triggers

| Trigger | Function |
| --- | --- |
| `trg_FreeRoomOnDischarge` | Frees the room automatically after a discharge |
| `trg_OccupyRoomOnAdmission` | Marks the room as occupied after an admission |
| `trg_PreventDeleteDoctorWithAppointments` | Blocks deleting a doctor who has appointments |
| `trg_GenerateBillOnDischarge` | Generates a bill based on the length of stay |

## Project structure

```
.
├── 0_Create_Database/        # CREATE DATABASE
├── 1_Careate_Tabels/         # Table scripts 01–07
├── 2_insert_sample_data/     # Sample data (08)
├── 3_Procedures/             # Stored procedures (09, 10, 12)
├── 4_Triggers/               # Triggers (13–16)
├── ERD_Hospital.png
└── Hospital_DB_Documentation_Complete.pdf
```

Run the scripts in numeric order.

## Sample queries

```sql
-- Available rooms
SELECT * FROM Rooms WHERE availability = 1;

-- Appointments per doctor
SELECT d.name AS DoctorName, COUNT(a.appointment_id) AS TotalAppointments
FROM Doctors d
LEFT JOIN Appointments a ON d.doctor_id = a.doctor_id
GROUP BY d.name;

-- Unpaid bills
SELECT * FROM Bills WHERE status = 'Unpaid';
```

## How to test

1. Create the database and tables by running the scripts in order.
2. Run `08_insert_sample_data.sql` to load the sample data.
3. Call the stored procedures, for example `AddAppointment` and `GetAvailableRoomsByType`.
4. Insert, update or delete admissions and doctors to see the triggers fire.
5. Query the tables and confirm the expected behavior.

## Author

**Amr Amgad Mashaly**, April 2025. Shared for educational use; feel free to fork or extend it.
