# School & College ERP — Multi-Tenant SaaS Product

Architecture, PostgreSQL multi-tenant schema, RBAC, REST API specification, and phased execution plan for a **100% proprietary, commercial School & College ERP SaaS** (zero GPL dependencies).

> **Stack:** **Next.js** (TypeScript) + **FastAPI** (Python) + **PostgreSQL** (Row-Level Security) + **Redis**

---

## Documentation Index

| Document | Description |
| :--- | :--- |
| [Project Plan](docs/project-plan.md) | Phased execution roadmap (Phases 0–8), deliverables, and acceptance criteria |
| [Architecture](docs/architecture.md) | Multi-tenant SaaS architecture, Next.js + FastAPI + PostgreSQL + Redis stack, tenant isolation, and repo layout |
| [Database Schema](docs/schema.md) | Complete PostgreSQL relational schema (`tenant_id` + RLS), ER diagram, enums, indexes, and constraints across all 5 modules + SaaS billing |
| [Workflows, RBAC & APIs](docs/workflows.md) | Student lifecycle state machines, Role-Based Access Control matrix, and FastAPI REST endpoint map |
| [Development & GitHub Guide](docs/github-setup.md) | Local dev setup (Docker Compose, Poetry/uv, Next.js, Alembic migrations) and GitHub workflow |

---

## Covered Modules

0. **SaaS Platform & Multi-Tenancy** — Tenants (Schools/Colleges), Campuses, Subscriptions, Plans & Feature Flags
1. **Admissions, Student Profiles & Parent/Guardian Records** — Online applications, merit ranking, document verification, student/guardian accounts
2. **Academics, Timetable & Attendance** — K-12 (Grade/Section) & College (Program/Semester/Credits), timetable conflict checks, biometric/manual attendance
3. **Exams, Assessments & Gradebooks** — Grading scales, exam schedules, marks entry, SGPA/CGPA, report cards & PDF transcripts
4. **Fee Structure, Invoicing & Payments** — Fee templates, bulk invoicing, scholarships, late fees, Razorpay/Stripe webhooks & receipts
5. **Library, Hostel & Transport Management** — Barcode book circulation & fines, hostel room/bed allocation & mess plans, bus routes & student passes
