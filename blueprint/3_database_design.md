# Database Design: National PMIS - Ghana

## 1. Design Philosophy
The PMIS database schema is built on the principles of **Referential Integrity**, **Immutability of Audit Trails**, and **Normalization**. It uses UUIDs for primary keys to facilitate synchronization across distributed nodes.

---

## 2. Core Entities & Schema

### 2.1 Prisoner (Inmate) Identity
| Column | Data Type | Description |
| :--- | :--- | :--- |
| `prisoner_uuid` | UUID (PK) | Primary unique identifier. |
| `service_number` | VARCHAR (Unique)| The prison service number (e.g., GPS-2023-0001). |
| `nia_number` | VARCHAR (Unique) | Link to Ghana Card (NIA). |
| `first_name` | VARCHAR | Legal first name. |
| `last_name` | VARCHAR | Legal last name (Surname). |
| `date_of_birth` | DATE | Date of birth. |
| `gender` | ENUM | Male, Female, Other. |
| `nationality_id` | INT (FK) | Reference to Countries table. |
| `biometric_hash` | TEXT | Hash of biometric data stored in secure blob storage. |
| `status` | ENUM | In-Custody, Released, Transferred, Deceased, Escaped. |

### 2.2 Case & Sentencing
| Column | Data Type | Description |
| :--- | :--- | :--- |
| `case_uuid` | UUID (PK) | Unique case ID. |
| `prisoner_uuid` | UUID (FK) | Reference to Prisoner. |
| `court_case_no` | VARCHAR | Original court case reference. |
| `court_id` | INT (FK) | Reference to Court master table. |
| `offense_type_id`| INT (FK) | Reference to Offense types master list. |
| `sentence_type` | ENUM | Term, Life, Condemned, Remand. |
| `sentence_start` | DATE | Date sentence began. |
| `sentence_length` | INTERVAL | Duration (years, months, days). |
| `warrant_blob_url`| VARCHAR | Secure link to digital warrant document. |

### 2.3 Facilities & Housing
| Column | Data Type | Description |
| :--- | :--- | :--- |
| `prison_id` | INT (PK) | Facility ID. |
| `prison_name` | VARCHAR | e.g., Nsawam Medium Security. |
| `region_id` | INT (FK) | Reference to Regions of Ghana. |
| `capacity` | INT | Maximum approved population. |
| `current_count` | INT | Current occupancy (cached/derived). |

### 2.4 Movements & Transfers
| Column | Data Type | Description |
| :--- | :--- | :--- |
| `movement_uuid` | UUID (PK) | Movement ID. |
| `prisoner_uuid` | UUID (FK) | Reference to Prisoner. |
| `from_location` | VARCHAR | Origin. |
| `to_location` | VARCHAR | Destination. |
| `movement_type` | ENUM | Transfer, Court, Hospital, Labor, Release. |
| `departure_time` | TIMESTAMP | Actual time of departure. |
| `arrival_time` | TIMESTAMP | Actual time of arrival. |
| `escort_officer_id`| UUID (FK) | Reference to Officer table. |

---

## 3. Specialized Modules

### 3.1 Medical Records (HIPAA-Aligned)
*   `MedicalHistory`: Chronic conditions, allergies.
*   `ClinicVisits`: Date, symptoms, diagnosis, doctor.
*   `Medications`: Prescribed drugs, dosage, frequency.

### 3.2 Incident Management
*   `Incidents`: Type (Violence, Contraband, Strike), location, description.
*   `DisciplinaryActions`: Hearing date, adjudicator, punishment, duration.

### 3.3 Audit & Logging (Immutable)
*   `AuditLogs`: `log_uuid`, `timestamp`, `user_id`, `action_type`, `table_name`, `record_id`, `old_value`, `new_value`, `ip_address`.
*   *Note: Audit logs are stored in a partitioned table and never deleted.*

---

## 4. Entity Relationship Diagram (ERD) Description

The ERD follows a star-like pattern with the **Prisoner** at the center:

1.  **Prisoner (1) <---> (M) Cases:** An inmate can have multiple cases (concurrent or consecutive).
2.  **Case (1) <---> (1) Sentences:** Each case has a defined sentence.
3.  **Prisoner (1) <---> (M) Movements:** Tracking every movement the prisoner makes.
4.  **Prisoner (1) <---> (M) MedicalRecords:** Comprehensive health history.
5.  **Prisoner (1) <---> (M) DisciplinaryRecords:** Internal conduct logs.
6.  **Prison (1) <---> (M) Prisoners:** Current location mapping.
7.  **Officer (1) <---> (M) AuditLogs:** Tracking which officer performed which action.

---

## 5. Data Integrity & Security Features
*   **Encrypted Fields:** Sensitive data like `nia_number` and `medical_notes` are encrypted at the application layer before storage.
*   **Soft Deletes:** Records are never physically deleted; they are marked with `is_deleted = true` and `deleted_at`.
*   **Point-in-Time Recovery:** Continuous archival of WAL (Write Ahead Logs) to support restoration to any specific second in the past.
