# System Architecture

This ERP is designed as a **layered Frappe application**:

1. **Core Platform (`frappe/frappe`)** — Metadata-driven DocType engine, MariaDB ORM, Redis job queue & cache, REST/RPC API, Jinja/Print Formats, Role-Based Access Control (RBAC), Workflow engine, and Web Portal.
2. **Base Education App (`frappe/education`)** — Standard open-source Education DocTypes (`Student`, `Program`, `Course`, `Student Applicant`, `Student Group`, `Course Schedule`, `Student Attendance`, `Assessment Plan`, `Assessment Result`, `Fee Structure`, `Fees`).
3. **Custom Extension App (`edu_erp`)** — Our custom Frappe app for school (K-12) and college (UG/PG, semester/credit-based) workflows, plus **Library**, **Hostel**, **Transport**, **Scholarships**, and **Parent/Student Portal** enhancements.

---

## High-Level Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Layer"]
        Desk["Frappe Desk UI (Admin, Faculty, Accountant, Warden, Librarian)"]
        Portal["Web Portal (Students & Parents)"]
        Mobile["Mobile / REST API Consumers"]
    end

    subgraph Frappe["Frappe Framework (Python / Gunicorn / Werkzeug)"]
        Auth["Auth, Session & RBAC"]
        DocEngine["DocType Engine & Controllers"]
        Workflow["Workflow & Notification Engine"]
        API["REST API (/api/resource, /api/method)"]
        Print["PDF / Report Card / Receipt Generator (WeasyPrint / wkhtmltopdf)"]
    end

    subgraph Apps["Installed Frappe Apps"]
        Base["frappe (Core)"]
        Edu["frappe/education (Base Education)"]
        Custom["edu_erp (School & College Extensions)"]
    end

    subgraph Infra["Data & Async Infrastructure"]
        MariaDB[("MariaDB (Primary Relational DB)")]
        RedisCache[("Redis Cache & Session Store")]
        RedisQueue[("Redis Queue + RQ Workers (Emails, Bulk Fee Gen, Report Cards)")]
        Storage[("File Storage / S3 (Docs, ID Cards, Photos)")]
    end

    Desk --> Auth
    Portal --> Auth
    Mobile --> API
    Auth --> DocEngine
    DocEngine --> Apps
    Apps --> MariaDB
    DocEngine --> RedisCache
    Workflow --> RedisQueue
    Print --> Storage
```

---

## Supporting Both Schools (K-12) and Colleges (Higher-Ed)

A single `edu_erp` codebase supports both institutions via **Institution Mode** on `Education Settings` (or per `Academic Institution` / `Campus` if multi-campus):

| Concept | School (K-12) Mode | College / University Mode |
| :--- | :--- | :--- |
| **Academic Structure** | Grade / Class (e.g., Grade 10) + Section (10-A) | Degree Program (e.g., B.Tech CS) + Semester + Batch |
| **Curriculum** | Fixed subjects per grade | Core + Elective courses with Credit hours |
| **Attendance** | Daily homeroom / per-day attendance | Per-course / per-lecture attendance with % eligibility threshold |
| **Grading** | Term exams + Marks + Percentage / Grade | Internal + End-Sem + GPA / CGPA (4.0 or 10.0 scale) |
| **Fees** | Annual / Quarterly tuition + Transport + Books | Semester-wise tuition + Lab + Hostel + Mess + Exam fees |

---

## Custom App Repository Layout (`edu_erp`)

When initialized via `bench new-app edu_erp`, the repository structure will follow standard Frappe conventions:

```text
edu_erp/
├── edu_erp/
│   ├── hooks.py                  # App metadata, fixtures, doc_events, scheduler_events, portal_menu_items
│   ├── modules.txt               # Academics, Admissions, Fees, Library, Hostel, Transport
│   ├── config/                   # Workspace & desktop icons
│   ├── fixtures/                 # Custom Fields, Property Setters, Roles, Workflows, Print Formats
│   ├── admissions_ext/           # Customizations to Student Applicant & Merit List
│   ├── academics_ext/            # Timetable generator, Attendance eligibility, Credit rules
│   ├── assessments_ext/          # GPA/CGPA calculator, Report Card & Transcript print formats
│   ├── fees_ext/                 # Scholarship/Concession, Late Fee rules, Payment Gateway hooks
│   ├── library/                  # Library Book, Book Copy, Book Issue, Library Fine
│   ├── hostel/                   # Hostel Building, Hostel Room, Room Allocation, Mess Plan
│   ├── transport/                # Vehicle, Transport Route, Route Stop, Student Transport Pass
│   └── public/                   # Portal JS/CSS overrides
├── pyproject.toml
└── README.md
```

### Key Extension Mechanisms (No Core Hacking)
To stay upgrade-safe with upstream `frappe/frappe` and `frappe/education`:
- **Custom Fields & Property Setters** (exported as `fixtures`) add school/college fields to `Student`, `Program`, `Course`, and `Fees` without modifying `frappe/education` source files.
- **`doc_events` in `hooks.py`** attach validation and automation hooks (e.g., auto-calculate CGPA on `Assessment Result` submit, check library dues before issuing `Transfer Certificate`).
- **`override_doctype_class`** is used sparingly only when base controller methods must be extended.
- **`scheduler_events`** run nightly/daily jobs: attendance shortage alerts, overdue library fine accrual, and fee due-date reminders.

---

## Integration Points

- **Accounting**: Can run standalone with `Fees` + `Fee Payment Entry` inside `education`/`edu_erp`, or connect to **ERPNext Accounts** (`Sales Invoice`, `Payment Entry`, `Cost Center` per department/campus) if full double-entry accounting is installed.
- **Payment Gateways**: Razorpay / Stripe / PayU via `frappe/payments` app for online fee payment from the Student/Parent Portal.
- **Notifications**: Frappe `Notification` DocType for Email, SMS, and WhatsApp alerts (admission status, attendance absence, fee due reminders, exam results).
- **Biometric / RFID**: REST API endpoint (`/api/method/edu_erp.api.attendance.sync_biometric`) to ingest student/staff punch logs.
