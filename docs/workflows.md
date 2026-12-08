# Operational Workflows, RBAC & APIs

## 1. End-to-End Student Lifecycle

```mermaid
flowchart LR
    A["1. Student Applicant<br/>(Online / Desk)"] --> B["2. Merit / Document<br/>Review"]
    B --> C["3. Admission Approved<br/>& Student Created"]
    C --> D["4. Program & Course<br/>Enrollment"]
    D --> E["5. Fee Schedule &<br/>Fee Payment"]
    D --> F["6. Hostel / Transport /<br/>Library Onboarding"]
    E --> G["7. Timetable &<br/>Daily Attendance"]
    G --> H["8. Assessment Plan &<br/>Results / Transcript"]
    H --> I["9. Promotion or<br/>Alumni / TC"]
```

---

## 2. Key Business Rules & Hooks (`hooks.py`)

### Admissions -> Enrollment
- When `Student Applicant.application_status` transitions to `Approved`:
  - Auto-create `Student` + `Guardian` records and link Portal `User` accounts.
  - Trigger `Program Enrollment` draft for the selected `Program` and `Academic Year`.

### Attendance & Exam Eligibility
- **School Mode**: Daily attendance per `Student Group`; automated SMS/Email notification to `Guardian` if marked `Absent`.
- **College Mode**: Per-lecture attendance against `Course Schedule`; `edu_erp` calculates attendance % per `Course`. If below `Program.min_attendance_percentage` (default 75%), `Assessment Result` or Hall Ticket generation flags a `Detained / Shortage` warning unless overridden by `Academic Dean`.

### Assessments & GPA/CGPA
- Submitting `Assessment Result` validates scores against `Assessment Plan Criteria`, maps percentage to `Grading Scale`, and computes `credit_points_earned = course.credits * grade_point`.
- `Student Transcript` aggregates all submitted `Assessment Result`s for a student to compute **SGPA** (term) and **CGPA** (cumulative).

### Fees, Scholarships & Campus Services
- Submitting `Room Allocation` (Hostel) or `Student Transport Pass` (Transport) automatically appends the recurring monthly/term fee component to the student's next `Fees` invoice.
- Submitting `Book Issue` sets `Book Copy.status = "Issued"`. Nightly scheduler checks `due_date < today` -> marks `Overdue` and accrues daily fine.
- **No-Dues Clearance**: Before issuing a `Transfer Certificate` / `Alumni` status, `edu_erp` checks for unpaid `Fees` (`outstanding_amount > 0`) and unreturned `Book Issue` records.

---

## 3. Role-Based Access Control (RBAC) Matrix

| Role | Admissions & Students | Academics & Attendance | Exams & Grades | Fees & Scholarships | Library / Hostel / Transport |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **System Manager / Principal** | Full | Full | Full | Full | Full |
| **Admissions Officer** | Create, Read, Write, Submit | Read | — | Read | — |
| **Academic Coordinator / HOD** | Read | Full | Approve / Lock | Read | Read |
| **Instructor / Faculty** | Read (assigned groups) | Mark Attendance, View Timetable | Enter Scores (`Assessment Result`) | — | Borrow Books |
| **Accounts / Fee Officer** | Read | Read | — | Full (Fees, Schedules, Scholarships) | Read (for billing) |
| **Librarian** | Read | — | — | Read (fines) | Full (`library` module) |
| **Hostel Warden** | Read | Read | — | Read (hostel fees) | Full (`hostel` module) |
| **Transport Manager** | Read | — | — | Read (transport fees) | Full (`transport` module) |
| **Student** | Read own profile | Read own timetable & attendance | Read own results & transcript | Read & Pay own fees | Read own books, room & pass |
| **Guardian / Parent** | Read ward's profile | Read ward's attendance & timetable | Read ward's report cards | Read & Pay ward's fees | Read ward's pass & room |

---

## 4. Planned Custom REST API Endpoints (`edu_erp/api/`)

All endpoints use Frappe's standard `/api/method/edu_erp.api.<module>.<fn>` pattern with session/token auth:

- `edu_erp.api.attendance.sync_biometric` — Batch ingest RFID/biometric punch logs into `Student Attendance`
- `edu_erp.api.academics.get_student_timetable` — Weekly timetable for Student/Parent portal
- `edu_erp.api.assessments.get_transcript_summary` — Returns SGPA, CGPA, and subject-wise grades
- `edu_erp.api.fees.get_pending_dues` — Returns unpaid `Fees` + library fines + hostel/transport dues
- `edu_erp.api.library.scan_barcode_issue_return` — Fast issue/return by `Book Copy.barcode` and `Student` ID
