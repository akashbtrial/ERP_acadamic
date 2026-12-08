# Operational Workflows, RBAC & FastAPI Endpoints

## 1. End-to-End Student Lifecycle

```mermaid
flowchart LR
    A["1. Online Application<br/>(student_applicants)"] --> B["2. Merit & Document<br/>Verification"]
    B --> C["3. Admission Approved<br/>(Create Student + Guardian)"]
    C --> D["4. Program & Course<br/>Enrollment"]
    D --> E["5. Fee Invoice &<br/>Online Payment"]
    D --> F["6. Hostel / Transport /<br/>Library Onboarding"]
    E --> G["7. Timetable &<br/>Daily Attendance"]
    G --> H["8. Exams, SGPA/CGPA &<br/>PDF Transcript"]
    H --> I["9. Promotion or<br/>No-Dues & Alumni/TC"]
```

---

## 2. Core Business Rules & Domain Services

### Admissions -> Enrollment
- Approving a `student_applicants` record runs inside a single PostgreSQL transaction:
  1. Creates `users` accounts for Student & Guardian (sends invite/password-setup link).
  2. Creates `students`, `guardians`, and `student_guardians` rows.
  3. Creates a `program_enrollments` record for the target `academic_year_id` and `student_group_id`.

### Timetable & Attendance
- **Conflict Prevention**: Creating/updating `timetable_slots` checks for overlapping `(start_time, end_time)` on the same `day_of_week` for the same `instructor_id`, `room_id`, or `student_group_id`.
- **School Mode**: Daily attendance per `student_group_id`; async worker sends Email/SMS/WhatsApp alert to primary `guardians` when marked `ABSENT`.
- **College Mode**: Per-lecture attendance linked to `timetable_slot_id`; calculates attendance % per `course_id`. If below `programs.min_attendance_pct` (default `75%`), marks student as `Shortage` on exam eligibility unless overridden by `PRINCIPAL` / `COORDINATOR`.

### Exams, Grading & Transcripts
- Publishing `assessment_results` validates criteria scores, maps percentage to `grading_scale_intervals`, and computes `credit_points_earned = courses.credits * grade_point`.
- Generating `student_transcripts` aggregates all published `assessment_results` for a student to compute **SGPA** (term) and **CGPA** (cumulative), and renders a signed PDF to S3.

### Fees, Scholarships & Campus Services
- **Bulk Invoicing Worker**: Generating invoices for a `student_group` automatically deducts active `student_scholarships` and appends active `room_allocations` (Hostel) and `transport_passes` (Transport) monthly/term fees.
- **Payment Webhooks**: Razorpay/Stripe webhook handler verifies signature, records `fee_payments`, updates `fee_invoices.paid_amount` and `status` (`PARTIAL` / `PAID`), and generates a PDF receipt.
- **No-Dues Clearance**: Marking a student `TRANSFERRED` or `ALUMNI` is blocked if any `fee_invoices` has `status IN ('UNPAID', 'PARTIAL', 'OVERDUE')` or any `book_issues` has `status IN ('ISSUED', 'OVERDUE')`.

---

## 3. Role-Based Access Control (RBAC) Matrix

| Role | Admissions & Students | Academics & Attendance | Exams & Grades | Fees & Scholarships | Library / Hostel / Transport |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`SUPERADMIN`** (SaaS Owner) | Tenant/Plan Mgmt only | — | — | SaaS Subscriptions | — |
| **`PRINCIPAL`** (Tenant Admin) | Full | Full | Full | Full | Full |
| **`ADMISSIONS`** | Full | Read | — | Read | — |
| **`COORDINATOR`** (HOD) | Read | Full | Approve / Publish | Read | Read |
| **`FACULTY`** | Read (assigned groups) | Mark Attendance, View Timetable | Enter Marks | — | Borrow Books |
| **`ACCOUNTS`** | Read | Read | — | Full (Invoices, Scholarships, Refunds) | Read (for billing) |
| **`LIBRARIAN`** | Read | — | — | Read (fines) | Full (`library`) |
| **`WARDEN`** | Read | Read | — | Read (hostel fees) | Full (`hostel`) |
| **`TRANSPORT`** | Read | — | — | Read (transport fees) | Full (`transport`) |
| **`STUDENT`** | Read own profile | Read own timetable & attendance | Read own results & transcript | Read & Pay own invoices | Read own books, room & pass |
| **`GUARDIAN`** | Read ward's profile | Read ward's attendance & timetable | Read ward's report cards | Read & Pay ward's invoices | Read ward's pass & room |

---

## 4. FastAPI REST Endpoint Map (`/api/v1/...`)

All endpoints require `Authorization: Bearer <jwt>` (except `/auth/*`, `/public/admissions/*`, and `/webhooks/*`) and enforce `tenant_id` RLS context.

- **Platform & Auth**:
  - `POST /api/v1/auth/login`, `POST /api/v1/auth/refresh`
  - `POST /api/v1/tenants/register` (SaaS onboarding), `GET /api/v1/tenants/me`
- **Admissions & Students**:
  - `POST /api/v1/public/admissions/apply` (public school/college admission form)
  - `POST /api/v1/admissions/{id}/approve` (converts applicant -> student + guardian + enrollment)
  - `GET/POST/PATCH /api/v1/students`, `POST /api/v1/students/{id}/transfer-clearance`
- **Academics & Attendance**:
  - `CRUD /api/v1/programs`, `/courses`, `/student-groups`, `/timetable-slots`
  - `POST /api/v1/attendance/bulk` (classroom/lecture roll call)
  - `POST /api/v1/attendance/biometric-sync` (RFID/biometric device webhook)
- **Exams & Transcripts**:
  - `CRUD /api/v1/assessment-plans`, `POST /api/v1/assessment-results/bulk`
  - `POST /api/v1/transcripts/generate`, `GET /api/v1/transcripts/{id}/pdf`
- **Fees & Payments**:
  - `POST /api/v1/fees/invoices/bulk-generate` (triggers Celery/ARQ worker)
  - `POST /api/v1/fees/checkout` (creates Razorpay/Stripe order), `POST /api/v1/webhooks/payments/{provider}`
- **Campus (Library, Hostel, Transport)**:
  - `POST /api/v1/library/scan` (barcode issue/return)
  - `POST /api/v1/hostel/allocations`, `POST /api/v1/transport/passes`
