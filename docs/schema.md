# Frappe DocType Schema Specification

This document defines the **core DocTypes** from `frappe/education` and the **custom DocTypes / Custom Fields** added by `edu_erp`.

> **Frappe Conventions Used:**
> - `Link` = Foreign key to another DocType
> - `Table` = Child table (1-to-many owned records)
> - `Submittable` (`is_submittable: 1`) = Supports Draft (0) -> Submitted (1) -> Cancelled (2) lifecycle
> - `Naming Series` = Auto-generated IDs (e.g., `EDU-STU-.YYYY.-.#####`)

---

## Entity-Relationship Overview

```mermaid
erDiagram
    ACADEMIC_YEAR ||--o{ ACADEMIC_TERM : has
    PROGRAM ||--o{ PROGRAM_COURSE : defines
    COURSE ||--o{ PROGRAM_COURSE : included_in
    PROGRAM ||--o{ STUDENT_GROUP : groups
    ACADEMIC_YEAR ||--o{ STUDENT_GROUP : for_year

    STUDENT_APPLICANT ||--o| STUDENT : converts_to
    STUDENT ||--o{ STUDENT_GUARDIAN : has
    GUARDIAN ||--o{ STUDENT_GUARDIAN : linked_to
    STUDENT ||--o{ PROGRAM_ENROLLMENT : enrolls
    PROGRAM ||--o{ PROGRAM_ENROLLMENT : enrolled_in
    PROGRAM_ENROLLMENT ||--o{ COURSE_ENROLLMENT : selects

    STUDENT_GROUP ||--o{ COURSE_SCHEDULE : schedules
    INSTRUCTOR ||--o{ COURSE_SCHEDULE : teaches
    STUDENT ||--o{ STUDENT_ATTENDANCE : marks

    PROGRAM ||--o{ ASSESSMENT_PLAN : evaluates
    COURSE ||--o{ ASSESSMENT_PLAN : for_course
    GRADING_SCALE ||--o{ ASSESSMENT_PLAN : uses
    ASSESSMENT_PLAN ||--o{ ASSESSMENT_RESULT : produces
    STUDENT ||--o{ ASSESSMENT_RESULT : receives

    FEE_STRUCTURE ||--o{ FEE_SCHEDULE : generates
    FEE_SCHEDULE ||--o{ FEES : creates
    STUDENT ||--o{ FEES : billed_to
    SCHOLARSHIP_SCHEME ||--o{ STUDENT_SCHOLARSHIP : awards
    STUDENT ||--o{ STUDENT_SCHOLARSHIP : receives

    LIBRARY_BOOK ||--o{ BOOK_COPY : has_copies
    BOOK_COPY ||--o{ BOOK_ISSUE : issued_as
    STUDENT ||--o{ BOOK_ISSUE : borrows

    HOSTEL_BUILDING ||--o{ HOSTEL_ROOM : contains
    HOSTEL_ROOM ||--o{ ROOM_ALLOCATION : assigned_to
    STUDENT ||--o{ ROOM_ALLOCATION : resides_in

    TRANSPORT_ROUTE ||--o{ ROUTE_STOP : has_stops
    VEHICLE ||--o{ TRANSPORT_ROUTE : assigned_to
    STUDENT ||--o{ TRANSPORT_PASS : subscribes
    TRANSPORT_ROUTE ||--o{ TRANSPORT_PASS : uses
```

---

## Module 1: Admissions, Students & Guardians

### 1.1 `Student Applicant` *(Base: `frappe/education` + Custom Fields)*
- **Naming Series**: `EDU-APP-.YYYY.-.#####` | **Submittable**: No (Workflow-driven)
- **Key Fields**:
  - `first_name` (Data, Req), `middle_name` (Data), `last_name` (Data)
  - `application_date` (Date, Req), `program` (Link -> `Program`, Req), `academic_year` (Link -> `Academic Year`, Req)
  - `application_status` (Select: `Applied`, `Under Review`, `Shortlisted`, `Approved`, `Rejected`, `Admitted`)
  - `student_email_id` (Data), `date_of_birth` (Date), `gender` (Link -> `Gender`)
  - `guardian_name` (Data), `guardian_mobile` (Data), `guardian_email` (Data)
- **`edu_erp` Custom Fields**:
  - `institution_type` (Select: `School`, `College`)
  - `admission_quota` (Select: `General`, `Management`, `Scholarship`, `Sports`, `EWS`)
  - `entrance_exam_score` (Float), `merit_rank` (Int)
  - `documents_submitted` (Table -> `Applicant Document Checklist`)

### 1.2 `Student` *(Base: `frappe/education` + Custom Fields)*
- **Naming Series**: `EDU-STU-.YYYY.-.#####`
- **Key Fields**:
  - `student_name` (Data, Read-Only computed), `first_name` (Data, Req), `last_name` (Data)
  - `user` (Link -> `User` for Portal login), `student_applicant` (Link -> `Student Applicant`)
  - `joining_date` (Date), `date_of_birth` (Date), `blood_group` (Select)
  - `student_email_id` (Data, Unique), `student_mobile_number` (Data)
  - `guardians` (Table -> `Student Guardian`)
  - `enabled` (Check, default 1)
- **`edu_erp` Custom Fields**:
  - `roll_number` (Data, Unique per batch), `enrollment_number` (Data, Unique)
  - `aadhar_or_national_id` (Data), `category` (Select), `religion` (Data)
  - `medical_conditions` (Small Text), `emergency_contact_number` (Data)
  - `alumni_status` (Check), `transfer_certificate_issued` (Check)

### 1.3 `Guardian` *(Base: `frappe/education`)*
- **Naming Series**: `EDU-GRD-.YYYY.-.#####`
- **Key Fields**:
  - `guardian_name` (Data, Req), `email_address` (Data), `mobile_number` (Data, Req)
  - `occupation` (Data), `designation` (Data), `work_address` (Small Text)
  - `user` (Link -> `User` for Parent Portal login)

---

## Module 2: Academics, Timetable & Attendance

### 2.1 `Academic Year` & `Academic Term` *(Base: `frappe/education`)*
- **`Academic Year`**: `academic_year_name` (e.g. `2026-27`), `year_start_date` (Date), `year_end_date` (Date)
- **`Academic Term`**: `academic_year` (Link -> `Academic Year`), `term_name` (e.g. `Semester 1` / `Term 1`), `term_start_date`, `term_end_date`

### 2.2 `Program` *(Base: `frappe/education` + Custom Fields)*
- **Examples**: `Grade 10`, `B.Tech Computer Science`, `MBA`
- **Key Fields**:
  - `program_name` (Data, Req), `program_code` (Data, Unique), `department` (Link -> `Department`)
  - `courses` (Table -> `Program Course`: `course`, `required` Check, `course_name`)
- **`edu_erp` Custom Fields**:
  - `education_level` (Select: `Primary`, `Secondary`, `Higher Secondary`, `Undergraduate`, `Postgraduate`)
  - `total_credits_required` (Float — used in College mode)
  - `min_attendance_percentage` (Percent, default `75.0`)

### 2.3 `Course` *(Base: `frappe/education` + Custom Fields)*
- **Key Fields**: `course_name` (Data, Req), `course_code` (Data), `department` (Link -> `Department`)
- **`edu_erp` Custom Fields**:
  - `credits` (Float), `lecture_hours_per_week` (Int), `lab_hours_per_week` (Int)
  - `is_elective` (Check), `prerequisite_course` (Link -> `Course`)

### 2.4 `Program Enrollment` & `Course Enrollment` *(Base: `frappe/education`, Submittable)*
- **`Program Enrollment`**: `student` (Link), `program` (Link), `academic_year` (Link), `academic_term` (Link), `enrollment_date` (Date), `courses` (Table -> `Program Enrollment Course`)
- **`Course Enrollment`**: `student` (Link), `course` (Link), `program_enrollment` (Link)

### 2.5 `Student Group` *(Base: `frappe/education`)*
- Represents a Class Section (e.g. `10-A`) or College Batch (e.g. `CS-2026-Sem1-BatchA`).
- **Key Fields**: `student_group_name` (Data, Req), `group_based_on` (Select: `Batch`, `Course`, `Activity`), `program` (Link), `batch` (Link), `academic_year` (Link), `max_strength` (Int), `students` (Table -> `Student Group Student`), `instructors` (Table -> `Student Group Instructor`)

### 2.6 `Course Schedule` *(Base: `frappe/education`)*
- Represents a timetable slot.
- **Key Fields**: `student_group` (Link), `course` (Link), `instructor` (Link -> `Instructor`), `room` (Link -> `Room`), `schedule_date` (Date), `from_time` (Time), `to_time` (Time), `color` (Color)

### 2.7 `Student Attendance` *(Base: `frappe/education`, Submittable)*
- **Key Fields**: `student` (Link, Req), `student_group` (Link), `course_schedule` (Link), `date` (Date, Req), `status` (Select: `Present`, `Absent`, `Half Day`, `On Leave`)
- **`edu_erp` Custom Fields**:
  - `attendance_source` (Select: `Manual`, `Biometric`, `RFID`, `Portal`)
  - `leave_application` (Link -> `Student Leave Application`)

---

## Module 3: Exams, Assessments & Gradebooks

### 3.1 `Grading Scale` *(Base: `frappe/education`)*
- **Key Fields**: `grading_scale_name` (e.g. `CBSE 8-Point` or `10-Point CGPA`), `intervals` (Table -> `Grading Scale Interval`: `grade_code`, `threshold` %, `grade_description`, plus `edu_erp` custom field `grade_point` Float)

### 3.2 `Assessment Plan` *(Base: `frappe/education`, Submittable)*
- **Key Fields**:
  - `assessment_name` (Data), `assessment_group` (Link -> `Assessment Group`, e.g. `Mid-Term`, `End-Sem`)
  - `program` (Link), `course` (Link), `student_group` (Link), `academic_year` (Link), `academic_term` (Link)
  - `grading_scale` (Link -> `Grading Scale`), `maximum_assessment_score` (Float)
  - `schedule_date` (Date), `from_time` (Time), `to_time` (Time), `room` (Link -> `Room`)
  - `assessment_criteria` (Table -> `Assessment Plan Criteria`: e.g. `Theory 70`, `Practical 30`)

### 3.3 `Assessment Result` *(Base: `frappe/education`, Submittable)*
- **Key Fields**:
  - `student` (Link), `assessment_plan` (Link), `course` (Link), `grading_scale` (Link)
  - `details` (Table -> `Assessment Result Detail`: `assessment_criteria`, `maximum_score`, `score`, `grade`)
  - `total_score` (Float), `maximum_score` (Float), `grade` (Data)
- **`edu_erp` Custom Fields**:
  - `is_absent` (Check), `grace_marks` (Float), `result_status` (Select: `Pass`, `Fail`, `Compartment`, `Withheld`)
  - `credit_points_earned` (Float — computed on submit for College GPA/CGPA)

### 3.4 `Student Transcript` *(Custom `edu_erp` DocType, Submittable)*
- **Naming Series**: `EDU-TRN-.YYYY.-.#####`
- Aggregates submitted `Assessment Result` records for a `Student` across `Academic Term`s to compute **SGPA** and **CGPA** (College) or **Overall Percentage & Rank** (School), with official PDF Print Format.

---

## Module 4: Fee Structure, Invoicing & Payments

### 4.1 `Fee Category` & `Fee Structure` *(Base: `frappe/education`)*
- **`Fee Category`**: `category_name` (e.g. `Tuition Fee`, `Lab Fee`, `Exam Fee`, `Library Fee`, `Hostel Fee`, `Transport Fee`)
- **`Fee Structure`** (Submittable): `program` (Link), `academic_year` (Link), `academic_term` (Link), `student_category` (Link), `components` (Table -> `Fee Component`: `fees_category`, `amount`, `discount`), `total_amount` (Currency)

### 4.2 `Fee Schedule` *(Base: `frappe/education`, Submittable)*
- Bulk-generates `Fees` invoices for all students in selected `Student Group`s.
- **Key Fields**: `fee_structure` (Link), `due_date` (Date), `posting_date` (Date), `student_groups` (Table), `send_email` (Check)

### 4.3 `Fees` *(Base: `frappe/education`, Submittable)*
- **Naming Series**: `EDU-FEE-.YYYY.-.#####`
- **Key Fields**:
  - `student` (Link), `program` (Link), `academic_year` (Link), `academic_term` (Link)
  - `posting_date` (Date), `due_date` (Date), `components` (Table -> `Fee Component`)
  - `grand_total` (Currency), `outstanding_amount` (Currency)
- **`edu_erp` Custom Fields**:
  - `scholarship_discount` (Currency), `late_fee_applied` (Currency)
  - `payment_status` (Select: `Unpaid`, `Partially Paid`, `Paid`, `Overdue`)

### 4.4 `Scholarship Scheme` & `Student Scholarship` *(Custom `edu_erp` DocTypes)*
- **`Scholarship Scheme`**: `scheme_name`, `discount_type` (`Percentage` / `Fixed Amount`), `discount_value`, `applicable_fee_categories` (Table), `eligibility_criteria` (Text)
- **`Student Scholarship`** (Submittable): `student` (Link), `scholarship_scheme` (Link), `academic_year` (Link), `approved_by` (Link -> `User`), `status` (`Active`, `Revoked`) — automatically deducts from generated `Fees`.

---

## Module 5: Library, Hostel & Transport *(Custom `edu_erp` DocTypes)*

### 5.1 Library Management (`library` module)
| DocType | Naming Series | Key Fields |
| :--- | :--- | :--- |
| **`Library Book`** | `ISBN` / `EDU-BK-.#####` | `title` (Data, Req), `authors` (Data), `isbn` (Data, Unique), `publisher` (Data), `category` (Select: `Textbook`, `Reference`, `Fiction`, `Journal`), `edition` (Data), `shelf_location` (Data) |
| **`Book Copy`** | `EDU-CPY-.#####` | `library_book` (Link -> `Library Book`), `accession_number` (Data, Unique), `barcode` (Barcode), `condition` (Select: `New`, `Good`, `Damaged`, `Lost`), `status` (Select: `Available`, `Issued`, `Reserved`, `Maintenance`) |
| **`Book Issue`** *(Submittable)* | `EDU-ISS-.YYYY.-.#####` | `book_copy` (Link -> `Book Copy`), `member_type` (Select: `Student`, `Instructor`), `member` (Dynamic Link), `issue_date` (Date), `due_date` (Date), `return_date` (Date), `fine_amount` (Currency), `status` (Select: `Issued`, `Returned`, `Overdue`) |

### 5.2 Hostel Management (`hostel` module)
| DocType | Naming Series | Key Fields |
| :--- | :--- | :--- |
| **`Hostel Building`** | `building_name` | `building_name` (Data, Req), `gender_type` (Select: `Boys`, `Girls`, `Co-Ed`), `warden` (Link -> `Employee`), `total_rooms` (Int) |
| **`Hostel Room`** | `EDU-RM-.#####` | `hostel_building` (Link -> `Hostel Building`), `room_number` (Data), `room_type` (Select: `Single`, `Double`, `Triple`, `Dormitory`), `capacity` (Int), `occupied_beds` (Int), `monthly_fee` (Currency), `amenities` (Small Text) |
| **`Room Allocation`** *(Submittable)* | `EDU-HAL-.YYYY.-.#####` | `student` (Link -> `Student`), `hostel_room` (Link -> `Hostel Room`), `academic_year` (Link), `from_date` (Date), `to_date` (Date), `mess_plan` (Select: `Veg`, `Non-Veg`, `None`), `status` (Select: `Active`, `Vacated`) |

### 5.3 Transport Management (`transport` module)
| DocType | Naming Series | Key Fields |
| :--- | :--- | :--- |
| **`Vehicle`** | `registration_number` | `registration_number` (Data, Unique), `vehicle_type` (Select: `Bus`, `Van`), `capacity` (Int), `driver_name` (Data), `driver_mobile` (Data), `insurance_expiry` (Date), `gps_device_id` (Data) |
| **`Transport Route`** | `route_code` | `route_name` (Data, Req), `route_code` (Data, Unique), `vehicle` (Link -> `Vehicle`), `stops` (Table -> `Route Stop`: `stop_name`, `pickup_time`, `drop_time`, `distance_km`, `monthly_fee`) |
| **`Student Transport Pass`** *(Submittable)* | `EDU-TRP-.YYYY.-.#####` | `student` (Link -> `Student`), `transport_route` (Link -> `Transport Route`), `route_stop` (Data), `academic_year` (Link), `valid_from` (Date), `valid_upto` (Date), `fee_amount` (Currency), `status` (Select: `Active`, `Expired`, `Cancelled`) |
