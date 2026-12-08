# School & College ERP (Frappe + Frappe Education)

Architecture, DocType schema, role-based access control, and deployment blueprint for a **School & College ERP** built on the open-source **Frappe Framework** (`frappe/frappe`) and **Frappe Education** (`frappe/education`), extended with a custom Frappe app (`edu_erp`).

> **Status:** Architecture & Schema Specification (ready for GitHub initialization and Frappe Bench / Docker implementation).

---

## Documentation Index

| Document | Description |
| :--- | :--- |
| [Project Plan](docs/project-plan.md) | Phased execution roadmap (Phases 0–8), deliverables, and acceptance criteria |
| [Architecture](docs/architecture.md) | High-level system architecture, Frappe stack, custom app layout (`edu_erp`), multi-campus / K-12 + Higher-Ed support, and integration boundaries |
| [DocType Schema](docs/schema.md) | Complete Frappe DocType definitions, field types, Link/Table relationships, ER diagram, and naming series across all 5 modules |
| [Workflows & RBAC](docs/workflows.md) | End-to-end operational workflows (Admissions -> Enrollment -> Attendance -> Exams -> Fees -> Library/Hostel/Transport) and Role/Permission matrix |
| [GitHub & Deployment Guide](docs/github-setup.md) | How to initialize this repo with GitHub, scaffold `edu_erp` with `bench`, and run via Docker or native `frappe-bench` |

---

## Covered Modules

1. **Admissions, Student Profiles & Parent/Guardian Records** (extends `Student Applicant`, `Student`, `Guardian`)
2. **Academics** — Programs, Courses, Batches, Academic Years/Terms, Timetable & Attendance (extends `Program`, `Course`, `Student Group`, `Course Schedule`, `Student Attendance`)
3. **Exams, Assessments & Gradebooks** — Assessment Plans, Grading Scales, Exam Results, Report Cards & College Transcripts (extends `Assessment Plan`, `Assessment Result`, `Grading Scale`)
4. **Fee Structure, Invoicing & Payments** — Fee Categories, Structures, Schedules, Scholarships/Concessions, Payment Entries & Receipts (extends `Fee Structure`, `Fee Schedule`, `Fees`)
5. **Library, Hostel & Transport Management** — Custom `edu_erp` DocTypes integrated with `Student` and `Fees`
