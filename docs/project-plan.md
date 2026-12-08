# Detailed Project Plan: Multi-Tenant School & College ERP SaaS

This plan covers building, testing, and launching the **proprietary School & College ERP SaaS** using **Next.js (TypeScript)** + **FastAPI (Python)** + **PostgreSQL (RLS)** + **Redis**.

---

## Roadmap Overview

```mermaid
flowchart LR
    P0["Phase 0<br/>Monorepo & Docker Infra"] --> P1["Phase 1<br/>Multi-Tenancy, Auth & RBAC"]
    P1 --> P2["Phase 2<br/>Admissions & Students"]
    P2 --> P3["Phase 3<br/>Academics & Attendance"]
    P3 --> P4["Phase 4<br/>Exams & Transcripts"]
    P2 --> P5["Phase 5<br/>Fees & Payment Gateway"]
    P5 --> P6["Phase 6<br/>Library, Hostel & Transport"]
    P4 --> P7["Phase 7<br/>Portal, PDFs & SaaS Billing"]
    P6 --> P7
    P7 --> P8["Phase 8<br/>QA, Migration & Launch"]
```

---

## Phase 0: Monorepo, Docker & CI/CD Foundation
**Goal:** Reproducible local dev environment and automated CI checks.

- **Tasks:**
  - [ ] Initialize monorepo (`apps/web` Next.js 15 + TypeScript + Tailwind + shadcn/ui; `apps/api` FastAPI + SQLAlchemy 2.0 + Alembic).
  - [ ] Create `docker-compose.yml` with **PostgreSQL 16**, **Redis 7**, **MinIO** (local S3), API, and Web services.
  - [ ] Configure GitHub Actions CI (`.github/workflows/ci.yml`): `ruff`, `mypy`, `pytest` for API; `eslint`, `tsc --noEmit`, `next build` for Web.
- **Deliverables:** Working `docker compose up` stack, healthcheck endpoint (`GET /health`), CI pipeline.
- **Acceptance Criteria:** New developer can boot full stack locally in < 5 minutes.

---

## Phase 1: Multi-Tenancy, Auth, RBAC & SaaS Core
**Goal:** Bulletproof tenant isolation (PostgreSQL RLS) and role-based access control.

- **Tasks:**
  - [ ] Implement `plans`, `tenants`, `subscriptions`, `campuses`, `users`, `user_roles` tables + Alembic migrations.
  - [ ] Build FastAPI tenant-resolution middleware (from subdomain `*.yourerp.com`, custom domain, or `X-Tenant-Slug` header) + PostgreSQL RLS session setter (`SET LOCAL app.current_tenant_id`).
  - [ ] Implement JWT access + refresh tokens, password reset, and `require_roles(...)` dependency guards.
  - [ ] Build Next.js login, tenant switcher, and **SaaS Super-Admin Console** (create/suspend tenants).
- **Deliverables:** RLS-enforced DB layer, Auth endpoints, RBAC test suite proving zero cross-tenant leakage.
- **Acceptance Criteria:** Integration tests verify Tenant A cannot read/write Tenant B records even via raw SQL queries.

---

## Phase 2: Admissions, Student Profiles & Parent/Guardian Records
**Goal:** Public online admission forms and automated student/guardian onboarding.

- **Tasks:**
  - [ ] Create `student_applicants`, `applicant_documents`, `students`, `guardians`, `student_guardians` tables.
  - [ ] Build public tenant-branded Admission Application page (`/apply`) with S3 presigned document uploads.
  - [ ] Implement Staff Admission Review & Merit Ranking UI + atomic `POST /admissions/{id}/approve` (creates Student, Guardian, Portal Users, and Enrollment).
  - [ ] Build Student & Guardian directory, profile view, and CSV bulk importer.
- **Deliverables:** Public admission form, approval transaction, Student/Guardian CRUD UI & API.
- **Acceptance Criteria:** Approving an applicant creates linked Student & Guardian accounts and sends onboarding emails.

---

## Phase 3: Academics, Timetable & Attendance
**Goal:** Support both School (`SCHOOL`) and College (`COLLEGE`) academic models.

- **Tasks:**
  - [ ] Create `academic_years`, `academic_terms`, `departments`, `programs`, `courses`, `program_courses`, `student_groups`, `program_enrollments`, `course_enrollments`, `rooms`, `timetable_slots`, `student_attendance`.
  - [ ] Implement timetable conflict validator (no overlapping instructor, room, or student group).
  - [ ] Build interactive Weekly Timetable UI and fast Classroom/Lecture Attendance Roll-Call UI.
  - [ ] Implement `POST /attendance/biometric-sync` + Redis worker for daily absence alerts to Guardians and College attendance-shortage calculation.
- **Deliverables:** Academics API & UI, conflict-free timetable builder, attendance tracker & shortage report.
- **Acceptance Criteria:** Overlapping timetable slots return `409 Conflict`; marking a student absent queues a guardian notification.

---

## Phase 4: Exams, Assessments & Gradebooks / Transcripts
**Goal:** Marks entry, automated grading, SGPA/CGPA, and PDF report cards/transcripts.

- **Tasks:**
  - [ ] Create `grading_scales`, `grading_scale_intervals`, `assessment_plans`, `assessment_results`, `student_transcripts`.
  - [ ] Build Marks Entry grid UI (with absent/grace-marks handling and College attendance-eligibility check).
  - [ ] Implement SGPA/CGPA calculation service and `WeasyPrint` HTML-to-PDF templates for **School Report Card** and **College Official Transcript**.
- **Deliverables:** Assessment APIs, Gradebook UI, PDF generator storing transcripts in S3.
- **Acceptance Criteria:** Publishing marks computes accurate grades/SGPA/CGPA and generates downloadable PDFs.

---

## Phase 5: Fee Structure, Invoicing, Scholarships & Payments
**Goal:** Automated fee billing, concessions, late fees, and online payment collection.

- **Tasks:**
  - [ ] Create `fee_categories`, `fee_structures`, `scholarship_schemes`, `student_scholarships`, `fee_invoices`, `fee_payments`.
  - [ ] Build Celery/ARQ worker for bulk `fee_invoices` generation (auto-applying scholarships + hostel/transport fees).
  - [ ] Integrate **Razorpay** & **Stripe** checkout + verified webhook handlers + automatic PDF Fee Receipt generation.
  - [ ] Implement daily late-fee & due-reminder scheduler.
- **Deliverables:** Fee management UI, bulk invoicing worker, online payment checkout & webhooks, PDF receipts.
- **Acceptance Criteria:** End-to-end test payment via Razorpay/Stripe sandbox marks invoice `PAID` and issues a PDF receipt.

---

## Phase 6: Library, Hostel & Transport Management
**Goal:** Full campus operations integrated with Student billing and No-Dues clearance.

- **Tasks:**
  - [ ] **Library:** `library_books`, `book_copies`, `book_issues` + barcode scan endpoint + nightly overdue fine job.
  - [ ] **Hostel:** `hostel_buildings`, `hostel_rooms`, `room_allocations` + bed capacity checks + monthly fee hook.
  - [ ] **Transport:** `vehicles`, `transport_routes`, `route_stops`, `transport_passes` + monthly fee hook.
  - [ ] **No-Dues Check:** Block student transfer/alumni clearance if unpaid invoices or unreturned library books exist.
- **Deliverables:** 3 campus modules (API + UI), barcode scan workflow, No-Dues enforcement.
- **Acceptance Criteria:** Issuing/returning books updates copy status; hostel/transport allocations appear on next fee invoice.

---

## Phase 7: Student/Parent Portal & SaaS Self-Service Billing
**Goal:** Polished self-service portal for families and automated SaaS subscription billing for you.

- **Tasks:**
  - [ ] Build dedicated **Student & Parent Portal** (`/portal`): Dashboard, Timetable, Attendance %, Report Cards/Transcripts, Fee Invoices & Pay Now, Library/Hostel/Transport status.
  - [ ] Build **Student ID Card** & **Bonafide/Transfer Certificate** PDF generators.
  - [ ] Integrate **Stripe Billing** for your SaaS plans (`STARTER`, `GROWTH`, `ENTERPRISE`) with student-count quota enforcement.
- **Deliverables:** Mobile-responsive Student/Parent Portal, PDF certificates, SaaS subscription billing.
- **Acceptance Criteria:** Parents can log in, view ward's attendance & grades, and pay fees from mobile/desktop.

---

## Phase 8: Security Audit, Data Migration & Production Launch
**Goal:** Harden security, onboard pilot schools/colleges, and go live.

- **Tasks:**
  - [ ] Run security & RLS penetration tests, rate limiting, and audit logging on sensitive actions (grade edits, fee waivers).
  - [ ] Build self-serve CSV/Excel onboarding templates (Students, Guardians, Courses, Library Books, Opening Balances).
  - [ ] Deploy to production (Cloudflare/Nginx + Managed PostgreSQL + Managed Redis + S3 + automated daily backups).
- **Deliverables:** Production deployment, automated backups, onboarding toolkit, pilot customer launch.
- **Acceptance Criteria:** Zero critical/high security findings; pilot school/college live on `<pilot>.yourerp.com`.
