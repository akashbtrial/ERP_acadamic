# Detailed Project Plan: School & College ERP (`edu_erp`)

This document outlines the end-to-end execution plan to build, test, and deploy the **School & College ERP** on **Frappe Framework (v15)** and **Frappe Education** (`frappe/education`), extended by the custom `edu_erp` app.

---

## Roadmap Overview

```mermaid
flowchart LR
    P0["Phase 0<br/>Infra & Bench Setup"] --> P1["Phase 1<br/>edu_erp Scaffolding & RBAC"]
    P1 --> P2["Phase 2<br/>Admissions & Students"]
    P2 --> P3["Phase 3<br/>Academics & Attendance"]
    P3 --> P4["Phase 4<br/>Exams & Transcripts"]
    P2 --> P5["Phase 5<br/>Fees & Scholarships"]
    P5 --> P6["Phase 6<br/>Library, Hostel & Transport"]
    P4 --> P7["Phase 7<br/>Portal, Prints & APIs"]
    P6 --> P7
    P7 --> P8["Phase 8<br/>QA, Migration & Go-Live"]
```

---

## Phase 0: Environment & Frappe Bench / Docker Setup
**Goal:** Establish a reproducible local and staging environment running Frappe v15 + `frappe/education`.

- **Tasks:**
  - [ ] Set up Docker Desktop (`frappe_docker`) or native `frappe-bench` (Python 3.11+, Node 18+, MariaDB 10.6+, Redis, `wkhtmltopdf`).
  - [ ] Initialize bench with `frappe` (`version-15`) and install `education` (`version-15`).
  - [ ] Create development site (`school.localhost`) and verify Desk UI + Education workspace load cleanly.
  - [ ] Configure GitHub Actions CI workflow (linting with `ruff`/`eslint`, Frappe unit test runner).
- **Deliverables:** `docker-compose.yml` (or `bench` setup script), `.github/workflows/ci.yml`, running base Frappe Education site.
- **Acceptance Criteria:** Admin can log into Desk, create an `Academic Year`, and view standard `Education` DocTypes.

---

## Phase 1: `edu_erp` App Scaffolding, Settings & RBAC
**Goal:** Create the custom `edu_erp` Frappe app and establish upgrade-safe extension foundations.

- **Tasks:**
  - [ ] Run `bench new-app edu_erp` and install on `school.localhost`.
  - [ ] Define `modules.txt` (`Admissions Ext`, `Academics Ext`, `Assessments Ext`, `Fees Ext`, `Library`, `Hostel`, `Transport`).
  - [ ] Create `Edu ERP Settings` (Single DocType) with `institution_mode` (`School` / `College` / `Multi-Campus`), `min_attendance_percentage` (default 75%), `late_fee_per_day`, and `library_fine_per_day`.
  - [ ] Configure custom `Role`s (`Admissions Officer`, `Academic Coordinator`, `Hostel Warden`, `Transport Manager`, `Librarian`, `Fee Officer`, `Guardian`) and export via `fixtures` in `hooks.py`.
- **Deliverables:** `edu_erp/` skeleton, `hooks.py` with `fixtures` config, `Edu ERP Settings` DocType, RBAC Role fixtures.
- **Acceptance Criteria:** `bench migrate` succeeds cleanly; roles appear with scoped permissions.

---

## Phase 2: Admissions, Student Profiles & Parent/Guardian Records
**Goal:** Digitize the complete admission funnel from online application to enrolled student profile.

- **Tasks:**
  - [ ] Add Custom Fields to `Student Applicant` (`institution_type`, `admission_quota`, `entrance_exam_score`, `merit_rank`, `documents_submitted` child table).
  - [ ] Create `Applicant Document Checklist` child DocType (Document Type, File Attachment, Verified Check).
  - [ ] Build Frappe `Workflow` on `Student Applicant`: `Applied` -> `Under Review` -> `Shortlisted` -> `Approved` / `Rejected` -> `Admitted`.
  - [ ] Implement `doc_events` hook on `Student Applicant` approval: auto-create `Student`, `Guardian`, and Portal `User` accounts, and draft `Program Enrollment`.
  - [ ] Add Custom Fields to `Student` (`roll_number`, `enrollment_number`, `aadhar_or_national_id`, `medical_conditions`, `emergency_contact_number`, `transfer_certificate_issued`).
- **Deliverables:** Custom field fixtures, `Applicant Document Checklist`, Admission Workflow, `admissions_ext/` Python controllers & tests.
- **Acceptance Criteria:** Approving a `Student Applicant` automatically creates a linked `Student` + `Guardian` + draft `Program Enrollment`.

---

## Phase 3: Academics, Timetable & Attendance
**Goal:** Support both K-12 (grade/section) and College (semester/credit/elective) academic operations.

- **Tasks:**
  - [ ] Add Custom Fields to `Program` (`education_level`, `total_credits_required`, `min_attendance_percentage`) and `Course` (`credits`, `lecture_hours_per_week`, `lab_hours_per_week`, `is_elective`, `prerequisite_course`).
  - [ ] Build prerequisite validation in `Course Enrollment` (College mode).
  - [ ] Add conflict-checking validation on `Course Schedule` (prevent double-booking same `Instructor`, `Room`, or `Student Group` at overlapping times).
  - [ ] Add Custom Fields to `Student Attendance` (`attendance_source`, `leave_application`).
  - [ ] Build Attendance Shortage Report & `scheduler_events` daily job to notify `Guardian` on `Absent` status and flag students below `min_attendance_percentage`.
- **Deliverables:** `academics_ext/` validations, Timetable conflict checker, Attendance Shortage Script Report, absence notification rules.
- **Acceptance Criteria:** Overlapping `Course Schedule` entries are blocked; daily attendance triggers guardian alert and updates shortage % accurately.

---

## Phase 4: Exams, Assessments & Gradebooks / Transcripts
**Goal:** Automate grading, GPA/CGPA computation, and official academic reporting.

- **Tasks:**
  - [ ] Add `grade_point` (Float) custom field to `Grading Scale Interval`.
  - [ ] Add Custom Fields to `Assessment Result` (`is_absent`, `grace_marks`, `result_status`, `credit_points_earned`).
  - [ ] Implement `on_submit` hook on `Assessment Result` to validate criteria scores, enforce attendance eligibility warning (College mode), and calculate `credit_points_earned = course.credits * grade_point`.
  - [ ] Create `Student Transcript` (Submittable DocType) to aggregate term-wise **SGPA** and cumulative **CGPA** (College) or **Overall Percentage & Rank** (School).
  - [ ] Design Jinja PDF Print Formats for **School Report Card** and **College Official Transcript**.
- **Deliverables:** `assessments_ext/` controllers, `Student Transcript` DocType, 2 PDF Print Formats, unit tests for SGPA/CGPA math.
- **Acceptance Criteria:** Submitting `Assessment Result`s updates `Student Transcript` SGPA/CGPA accurately and renders a clean PDF.

---

## Phase 5: Fee Structure, Invoicing, Scholarships & Payments
**Goal:** Automate fee generation, scholarship concessions, late fees, and online/offline fee collection.

- **Tasks:**
  - [ ] Create `Scholarship Scheme` and `Student Scholarship` (Submittable) DocTypes.
  - [ ] Add Custom Fields to `Fees` (`scholarship_discount`, `late_fee_applied`, `payment_status`).
  - [ ] Hook `Fee Schedule` -> `Fees` generation to automatically apply active `Student Scholarship` discounts.
  - [ ] Implement `scheduler_events` daily job to apply `late_fee_applied` on overdue `Fees` and send reminder notifications.
  - [ ] Integrate `frappe/payments` (Razorpay / Stripe) for online fee payment via Student/Parent Portal and build **Fee Receipt** PDF Print Format.
- **Deliverables:** `Scholarship Scheme`, `Student Scholarship`, `fees_ext/` hooks & scheduler, Fee Receipt Print Format.
- **Acceptance Criteria:** Generating a `Fee Schedule` applies scholarships automatically; paying online marks `Fees` as `Paid` and generates a receipt.

---

## Phase 6: Library, Hostel & Transport Management
**Goal:** Implement full campus operations integrated with `Student` and `Fees`.

- **Tasks:**
  - [ ] **Library (`library` module):** Build `Library Book`, `Book Copy` (with barcode), and `Book Issue` (Submittable); add `scheduler_events` for overdue fine calculation and barcode scan API.
  - [ ] **Hostel (`hostel` module):** Build `Hostel Building`, `Hostel Room` (bed capacity tracking), and `Room Allocation` (Submittable) with auto-billing hook to `Fees`.
  - [ ] **Transport (`transport` module):** Build `Vehicle`, `Transport Route` + `Route Stop` child table, and `Student Transport Pass` (Submittable) with auto-billing hook to `Fees`.
  - [ ] **No-Dues Clearance Hook:** Block `Transfer Certificate` / `Alumni` status on `Student` if `outstanding_amount > 0` on `Fees` or any `Book Issue` is unreturned.
- **Deliverables:** 9 custom DocTypes across `library`, `hostel`, `transport`; No-Dues validation hook; unit tests.
- **Acceptance Criteria:** Issuing a book updates `Book Copy.status`; allocating a hostel room decrements available beds and adds fee component; No-Dues blocks clearance if dues exist.

---

## Phase 7: Student/Parent Portal, Print Formats & External APIs
**Goal:** Provide self-service portals for students/parents and hardware/API integrations for staff.

- **Tasks:**
  - [ ] Configure `portal_menu_items` in `hooks.py` for Student & Guardian Portal views (Timetable, Attendance %, Results/Transcript, Pending Fees & Pay Now, Library Books, Transport Pass).
  - [ ] Build **Student ID Card** and **Transfer / Bonafide Certificate** PDF Print Formats.
  - [ ] Implement REST endpoints in `edu_erp/api/`:
    - `edu_erp.api.attendance.sync_biometric`
    - `edu_erp.api.academics.get_student_timetable`
    - `edu_erp.api.assessments.get_transcript_summary`
    - `edu_erp.api.fees.get_pending_dues`
    - `edu_erp.api.library.scan_barcode_issue_return`
- **Deliverables:** Portal pages/routes, PDF Print Formats, documented REST API endpoints with permission checks.
- **Acceptance Criteria:** Authenticated student/parent can view timetable, grades, and pay fees from the portal; biometric endpoint records valid `Student Attendance`.

---

## Phase 8: QA, Data Migration & Production Go-Live
**Goal:** Validate end-to-end reliability, migrate legacy spreadsheets, and launch securely.

- **Tasks:**
  - [ ] Write automated Frappe integration tests (`bench --site school.localhost run-tests --app edu_erp`) covering all DocType lifecycles and RBAC boundaries.
  - [ ] Prepare CSV/Excel **Data Import** templates for legacy Students, Guardians, Courses, Library Books, and Opening Fee Balances.
  - [ ] Conduct UAT (User Acceptance Testing) with school/college staff roles (Admissions, Faculty, Accounts, Librarian, Warden).
  - [ ] Set up production server (HTTPS/SSL via Nginx/Traefik, automated daily MariaDB + file backups to S3, Redis persistence, log monitoring).
- **Deliverables:** Passing test suite, Data Import templates, UAT sign-off checklist, Production Runbook.
- **Acceptance Criteria:** 100% of critical workflows pass UAT; automated daily backups verified with a test restore.
