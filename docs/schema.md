# PostgreSQL Multi-Tenant Database Schema

All tenant-scoped tables include `tenant_id UUID NOT NULL REFERENCES tenants(id)`, `created_at TIMESTAMPTZ`, `updated_at TIMESTAMPTZ`, and **PostgreSQL Row-Level Security (RLS)** so every query is strictly isolated per school/college.

```sql
-- Standard RLS policy applied to every tenant-scoped table
ALTER TABLE students ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON students
  USING (tenant_id = current_setting('app.current_tenant_id', true)::uuid);
```

---

## Entity-Relationship Overview

```mermaid
erDiagram
    TENANTS ||--o{ CAMPUSES : has
    TENANTS ||--o{ SUBSCRIPTIONS : subscribes
    PLANS ||--o{ SUBSCRIPTIONS : defines
    TENANTS ||--o{ USERS : owns

    ACADEMIC_YEARS ||--o{ ACADEMIC_TERMS : has
    PROGRAMS ||--o{ PROGRAM_COURSES : defines
    COURSES ||--o{ PROGRAM_COURSES : included_in
    PROGRAMS ||--o{ STUDENT_GROUPS : groups

    STUDENT_APPLICANTS ||--o| STUDENTS : converts_to
    STUDENTS ||--o{ STUDENT_GUARDIANS : has
    GUARDIANS ||--o{ STUDENT_GUARDIANS : linked_to
    STUDENTS ||--o{ PROGRAM_ENROLLMENTS : enrolls
    PROGRAM_ENROLLMENTS ||--o{ COURSE_ENROLLMENTS : selects

    STUDENT_GROUPS ||--o{ TIMETABLE_SLOTS : schedules
    STUDENTS ||--o{ STUDENT_ATTENDANCE : marks

    PROGRAMS ||--o{ ASSESSMENT_PLANS : evaluates
    GRADING_SCALES ||--o{ ASSESSMENT_PLANS : uses
    ASSESSMENT_PLANS ||--o{ ASSESSMENT_RESULTS : produces
    STUDENTS ||--o{ ASSESSMENT_RESULTS : receives

    FEE_STRUCTURES ||--o{ FEE_INVOICES : generates
    STUDENTS ||--o{ FEE_INVOICES : billed_to
    FEE_INVOICES ||--o{ FEE_PAYMENTS : paid_by
    SCHOLARSHIP_SCHEMES ||--o{ STUDENT_SCHOLARSHIPS : awards
    STUDENTS ||--o{ STUDENT_SCHOLARSHIPS : receives

    LIBRARY_BOOKS ||--o{ BOOK_COPIES : has_copies
    BOOK_COPIES ||--o{ BOOK_ISSUES : issued_as
    STUDENTS ||--o{ BOOK_ISSUES : borrows

    HOSTEL_BUILDINGS ||--o{ HOSTEL_ROOMS : contains
    HOSTEL_ROOMS ||--o{ ROOM_ALLOCATIONS : assigned_to
    STUDENTS ||--o{ ROOM_ALLOCATIONS : resides_in

    TRANSPORT_ROUTES ||--o{ ROUTE_STOPS : has_stops
    VEHICLES ||--o{ TRANSPORT_ROUTES : assigned_to
    STUDENTS ||--o{ TRANSPORT_PASSES : subscribes
```

---

## Module 0: SaaS Platform, Campuses & Auth

| Table | Key Columns | Notes |
| :--- | :--- | :--- |
| **`plans`** | `id` (PK), `code` (`STARTER`, `GROWTH`, `ENTERPRISE`), `max_students`, `price_monthly`, `features` (JSONB) | Global SaaS pricing tiers |
| **`tenants`** | `id` (PK), `name`, `slug` (UNIQUE), `custom_domain` (UNIQUE), `institution_mode` (`SCHOOL`, `COLLEGE`, `HYBRID`), `status` (`TRIAL`, `ACTIVE`, `SUSPENDED`), `settings` (JSONB) | One row per customer institution |
| **`subscriptions`** | `id`, `tenant_id` (FK), `plan_id` (FK), `status`, `current_period_start`, `current_period_end`, `stripe_customer_id` | SaaS billing state |
| **`campuses`** | `id`, `tenant_id` (FK), `name`, `code`, `address`, `timezone` | Multi-campus support per tenant |
| **`users`** | `id`, `tenant_id` (FK), `email`, `password_hash`, `full_name`, `phone`, `is_active`, `is_superadmin` | `UNIQUE(tenant_id, email)` |
| **`user_roles`** | `id`, `tenant_id` (FK), `user_id` (FK), `role` (`PRINCIPAL`, `ADMISSIONS`, `COORDINATOR`, `FACULTY`, `ACCOUNTS`, `LIBRARIAN`, `WARDEN`, `TRANSPORT`, `STUDENT`, `GUARDIAN`), `campus_id` (nullable FK) | Scoped RBAC assignments |

---

## Module 1: Admissions, Students & Guardians

### `student_applicants`
- `id` (UUID PK), `tenant_id` (FK), `campus_id` (FK), `application_no` (`UNIQUE(tenant_id, application_no)`)
- `first_name`, `middle_name`, `last_name`, `dob`, `gender`, `email`, `phone`
- `program_id` (FK -> `programs`), `academic_year_id` (FK -> `academic_years`)
- `admission_quota` (`GENERAL`, `MANAGEMENT`, `SCHOLARSHIP`, `SPORTS`, `EWS`)
- `entrance_score` (NUMERIC), `merit_rank` (INT)
- `status` (`APPLIED`, `UNDER_REVIEW`, `SHORTLISTED`, `APPROVED`, `REJECTED`, `ADMITTED`)
- `guardian_info` (JSONB)

### `applicant_documents`
- `id`, `tenant_id` (FK), `applicant_id` (FK -> `student_applicants`), `document_type`, `s3_key`, `verified` (BOOLEAN), `verified_by` (FK -> `users`)

### `students`
- `id` (UUID PK), `tenant_id` (FK), `campus_id` (FK), `user_id` (FK -> `users`), `applicant_id` (FK -> `student_applicants`)
- `admission_no` (`UNIQUE(tenant_id, admission_no)`), `roll_number`, `enrollment_number`
- `first_name`, `last_name`, `dob`, `blood_group`, `national_id`, `category`, `medical_conditions`, `emergency_contact`
- `status` (`ACTIVE`, `ALUMNI`, `TRANSFERRED`, `SUSPENDED`), `joining_date`

### `guardians` & `student_guardians`
- **`guardians`**: `id`, `tenant_id`, `user_id` (FK -> `users`), `full_name`, `email`, `phone`, `occupation`, `work_address`
- **`student_guardians`**: `id`, `tenant_id`, `student_id` (FK), `guardian_id` (FK), `relationship` (`FATHER`, `MOTHER`, `GUARDIAN`), `is_primary_contact` (BOOLEAN)

---

## Module 2: Academics, Timetable & Attendance

| Table | Key Columns & Constraints |
| :--- | :--- |
| **`academic_years`** | `id`, `tenant_id`, `name` (e.g. `2026-27`), `start_date`, `end_date`, `is_current` |
| **`academic_terms`** | `id`, `tenant_id`, `academic_year_id` (FK), `name` (e.g. `Sem 1` / `Term 1`), `start_date`, `end_date` |
| **`departments`** | `id`, `tenant_id`, `campus_id` (FK), `name`, `code`, `hod_user_id` (FK -> `users`) |
| **`programs`** | `id`, `tenant_id`, `department_id` (FK), `name`, `code`, `education_level` (`PRIMARY`, `SECONDARY`, `HIGHER_SEC`, `UG`, `PG`), `total_credits_required` (NUMERIC), `min_attendance_pct` (NUMERIC DEFAULT 75) |
| **`courses`** | `id`, `tenant_id`, `department_id` (FK), `name`, `code`, `credits` (NUMERIC), `lecture_hours`, `lab_hours`, `is_elective` (BOOLEAN), `prerequisite_course_id` (FK -> `courses`) |
| **`program_courses`** | `id`, `tenant_id`, `program_id` (FK), `course_id` (FK), `term_number` (INT), `is_mandatory` (BOOLEAN) |
| **`student_groups`** | `id`, `tenant_id`, `program_id` (FK), `academic_year_id` (FK), `name` (e.g. `10-A` or `CS-Sem1-A`), `max_strength` (INT), `class_teacher_id` (FK -> `users`) |
| **`program_enrollments`** | `id`, `tenant_id`, `student_id` (FK), `program_id` (FK), `academic_year_id` (FK), `academic_term_id` (FK), `student_group_id` (FK), `status` (`ENROLLED`, `PROMOTED`, `COMPLETED`) |
| **`course_enrollments`** | `id`, `tenant_id`, `program_enrollment_id` (FK), `student_id` (FK), `course_id` (FK), `UNIQUE(tenant_id, program_enrollment_id, course_id)` |
| **`rooms`** | `id`, `tenant_id`, `campus_id` (FK), `room_code`, `capacity`, `room_type` (`CLASSROOM`, `LAB`, `AUDITORIUM`) |
| **`timetable_slots`** | `id`, `tenant_id`, `student_group_id` (FK), `course_id` (FK), `instructor_id` (FK -> `users`), `room_id` (FK), `day_of_week` (0–6), `start_time`, `end_time` |
| **`student_attendance`** | `id`, `tenant_id`, `student_id` (FK), `student_group_id` (FK), `timetable_slot_id` (nullable FK), `attendance_date` (DATE), `status` (`PRESENT`, `ABSENT`, `HALF_DAY`, `ON_LEAVE`), `source` (`MANUAL`, `BIOMETRIC`, `RFID`, `PORTAL`) |

---

## Module 3: Exams, Assessments & Gradebooks

| Table | Key Columns & Constraints |
| :--- | :--- |
| **`grading_scales`** | `id`, `tenant_id`, `name` (e.g. `10-Point CGPA`, `CBSE 8-Point`) |
| **`grading_scale_intervals`** | `id`, `tenant_id`, `grading_scale_id` (FK), `grade_code`, `min_pct`, `max_pct`, `grade_point` (NUMERIC) |
| **`assessment_plans`** | `id`, `tenant_id`, `academic_term_id` (FK), `program_id` (FK), `course_id` (FK), `student_group_id` (FK), `grading_scale_id` (FK), `exam_type` (`INTERNAL`, `MID_TERM`, `END_SEM`, `FINAL`), `max_score` (NUMERIC), `exam_date`, `criteria` (JSONB e.g. Theory 70 / Lab 30) |
| **`assessment_results`** | `id`, `tenant_id`, `assessment_plan_id` (FK), `student_id` (FK), `score_breakdown` (JSONB), `total_score`, `grace_marks`, `grade_code`, `grade_point`, `credit_points_earned`, `result_status` (`PASS`, `FAIL`, `ABSENT`, `WITHHELD`), `published` (BOOLEAN) |
| **`student_transcripts`** | `id`, `tenant_id`, `student_id` (FK), `academic_term_id` (FK), `sgpa` (NUMERIC), `cgpa` (NUMERIC), `overall_pct` (NUMERIC), `rank` (INT), `pdf_s3_key`, `issued_at` |

---

## Module 4: Fee Structure, Invoicing & Payments

| Table | Key Columns & Constraints |
| :--- | :--- |
| **`fee_categories`** | `id`, `tenant_id`, `name` (`Tuition`, `Lab`, `Exam`, `Library`, `Hostel`, `Transport`) |
| **`fee_structures`** | `id`, `tenant_id`, `program_id` (FK), `academic_year_id` (FK), `academic_term_id` (nullable FK), `components` (JSONB: `[{category_id, amount}]`), `total_amount` (NUMERIC(12,2)) |
| **`scholarship_schemes`** | `id`, `tenant_id`, `name`, `discount_type` (`PERCENTAGE`, `FIXED`), `discount_value` (NUMERIC(12,2)), `applicable_categories` (JSONB) |
| **`student_scholarships`** | `id`, `tenant_id`, `student_id` (FK), `scheme_id` (FK), `academic_year_id` (FK), `approved_by` (FK -> `users`), `status` (`ACTIVE`, `REVOKED`) |
| **`fee_invoices`** | `id`, `tenant_id`, `invoice_no` (`UNIQUE`), `student_id` (FK), `academic_year_id` (FK), `academic_term_id` (nullable FK), `line_items` (JSONB), `gross_amount`, `scholarship_discount`, `late_fee`, `net_amount`, `paid_amount`, `due_date`, `status` (`UNPAID`, `PARTIAL`, `PAID`, `OVERDUE`, `CANCELLED`) |
| **`fee_payments`** | `id`, `tenant_id`, `invoice_id` (FK), `student_id` (FK), `amount` (NUMERIC(12,2)), `payment_method` (`RAZORPAY`, `STRIPE`, `UPI`, `CARD`, `CASH`, `BANK_TRANSFER`), `gateway_txn_id`, `paid_at`, `receipt_no`, `receipt_s3_key` |

---

## Module 5: Library, Hostel & Transport

### 5.1 Library
- **`library_books`**: `id`, `tenant_id`, `title`, `authors`, `isbn`, `publisher`, `category`, `edition`, `shelf_location`
- **`book_copies`**: `id`, `tenant_id`, `book_id` (FK), `accession_no` (`UNIQUE`), `barcode` (`UNIQUE`), `condition` (`NEW`, `GOOD`, `DAMAGED`, `LOST`), `status` (`AVAILABLE`, `ISSUED`, `RESERVED`, `MAINTENANCE`)
- **`book_issues`**: `id`, `tenant_id`, `book_copy_id` (FK), `borrower_user_id` (FK -> `users`), `issue_date`, `due_date`, `return_date`, `fine_amount` (NUMERIC(10,2)), `status` (`ISSUED`, `RETURNED`, `OVERDUE`)

### 5.2 Hostel
- **`hostel_buildings`**: `id`, `tenant_id`, `campus_id` (FK), `name`, `gender_type` (`BOYS`, `GIRLS`, `CO_ED`), `warden_user_id` (FK -> `users`)
- **`hostel_rooms`**: `id`, `tenant_id`, `building_id` (FK), `room_number`, `room_type` (`SINGLE`, `DOUBLE`, `TRIPLE`, `DORM`), `capacity` (INT), `occupied_beds` (INT), `monthly_fee` (NUMERIC(10,2))
- **`room_allocations`**: `id`, `tenant_id`, `student_id` (FK), `room_id` (FK), `academic_year_id` (FK), `from_date`, `to_date`, `mess_plan` (`VEG`, `NON_VEG`, `NONE`), `status` (`ACTIVE`, `VACATED`)

### 5.3 Transport
- **`vehicles`**: `id`, `tenant_id`, `campus_id` (FK), `registration_no` (`UNIQUE`), `vehicle_type` (`BUS`, `VAN`), `capacity` (INT), `driver_name`, `driver_phone`, `insurance_expiry`, `gps_device_id`
- **`transport_routes`**: `id`, `tenant_id`, `route_code` (`UNIQUE`), `route_name`, `vehicle_id` (FK)
- **`route_stops`**: `id`, `tenant_id`, `route_id` (FK), `stop_name`, `stop_order` (INT), `pickup_time`, `drop_time`, `monthly_fee` (NUMERIC(10,2))
- **`transport_passes`**: `id`, `tenant_id`, `student_id` (FK), `route_id` (FK), `stop_id` (FK), `academic_year_id` (FK), `valid_from`, `valid_upto`, `status` (`ACTIVE`, `EXPIRED`, `CANCELLED`)
