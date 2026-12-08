# System Architecture (Multi-Tenant SaaS)

This system is a **100% proprietary, multi-tenant SaaS ERP** built from the ground up for **Schools (K-12)** and **Colleges (Higher-Ed)**. It has **zero GPL/copyleft dependencies**, giving you full commercial IP ownership.

---

## High-Level Architecture

```mermaid
flowchart TB
    subgraph Clients["Client Layer (Next.js App Router — TypeScript)"]
        SuperAdmin["SaaS Super-Admin Console<br/>(Tenants, Plans, Billing)"]
        AdminUI["Institution Desk UI<br/>(Principal, Faculty, Accounts, Warden, Librarian)"]
        PortalUI["Student & Parent Portal<br/>(Timetable, Attendance, Grades, Fee Pay)"]
    end

    subgraph Edge["Edge / Gateway"]
        Proxy["Reverse Proxy / Subdomain Router<br/>(*.yourerp.com or custom domains)"]
    end

    subgraph Backend["Backend API (FastAPI — Python 3.11+)"]
        Auth["JWT + Refresh Auth & Tenant Resolver"]
        RBAC["Permission & Feature-Flag Guard"]
        CoreAPI["Modular Domain Services<br/>(Admissions, Academics, Exams, Fees, Campus)"]
        PDF["PDF Engine (WeasyPrint / ReportLab)<br/>Report Cards, Transcripts, Receipts, ID Cards"]
    end

    subgraph Async["Async Workers (Redis + Celery / ARQ)"]
        Worker["Background Workers<br/>(Bulk Fee Gen, Overdue Fines, Emails/SMS/WhatsApp)"]
    end

    subgraph Data["Data & Storage Layer"]
        PG[("PostgreSQL 16<br/>Shared DB + Row-Level Security (tenant_id)")]
        Redis[("Redis<br/>Cache, Rate Limit, Job Broker")]
        S3[("S3-Compatible Object Storage<br/>Student Docs, Photos, Generated PDFs")]
    end

    Clients --> Proxy
    Proxy --> Auth
    Auth --> RBAC
    RBAC --> CoreAPI
    CoreAPI --> PDF
    CoreAPI --> PG
    CoreAPI --> Redis
    CoreAPI --> S3
    Redis --> Worker
    Worker --> PG
    Worker --> S3
```

---

## Multi-Tenancy Strategy

- **Subdomain / Custom Domain Routing**: Each school or college gets `<school>.yourerp.com` (or a mapped custom domain). The FastAPI middleware resolves `tenant_id` from the `Host` header or JWT claim.
- **Database Isolation (Shared Schema + PostgreSQL RLS)**:
  - Every domain table includes `tenant_id UUID NOT NULL REFERENCES tenants(id)`.
  - **PostgreSQL Row-Level Security (RLS)** policies enforce `tenant_id = current_setting('app.current_tenant_id')::uuid` at the database level so cross-tenant data leaks are impossible even if an application query misses a filter.
- **Institution Mode per Tenant**:
  - `tenants.institution_mode` (`SCHOOL`, `COLLEGE`, or `HYBRID`) controls UI labels and academic rules per customer:

| Concept | `SCHOOL` (K-12) Mode | `COLLEGE` (Higher-Ed) Mode |
| :--- | :--- | :--- |
| **Academic Structure** | Grade / Class (e.g., Grade 10) + Section (10-A) | Degree Program (e.g., B.Tech CS) + Semester + Batch |
| **Curriculum** | Fixed subjects per grade | Core + Elective courses with Credit hours & prerequisites |
| **Attendance** | Daily homeroom / per-day attendance | Per-course / per-lecture attendance with % exam eligibility |
| **Grading** | Term exams + Marks + Percentage / Grade | Internal + End-Sem + SGPA / CGPA (4.0 or 10.0 scale) |
| **Fees** | Annual / Quarterly tuition + Transport + Books | Semester tuition + Lab + Hostel + Mess + Exam fees |

---

## Monorepo Structure

```text
erp-saas/
├── apps/
│   ├── web/                        # Next.js 15 (App Router, TypeScript, Tailwind, shadcn/ui)
│   │   ├── app/
│   │   │   ├── (marketing)/        # SaaS landing & signup
│   │   │   ├── (admin)/            # Institution staff dashboard
│   │   │   ├── (portal)/           # Student & Parent self-service portal
│   │   │   └── (superadmin)/       # SaaS tenant & subscription console
│   │   └── lib/api-client.ts       # Typed OpenAPI client generated from FastAPI
│   │
│   └── api/                        # FastAPI (Python 3.11+, SQLAlchemy 2.0 async, Alembic)
│       ├── app/
│       │   ├── core/               # Config, DB session + RLS context, JWT, RBAC, storage
│       │   ├── modules/
│       │   │   ├── tenants/        # SaaS tenants, campuses, plans, subscriptions
│       │   │   ├── admissions/     # Applicants, merit, document checklist
│       │   │   ├── students/       # Student & Guardian profiles, enrollment
│       │   │   ├── academics/      # Years, terms, programs, courses, timetable, attendance
│       │   │   ├── assessments/    # Grading scales, exams, marks, SGPA/CGPA, transcripts
│       │   │   ├── fees/           # Fee structures, invoices, scholarships, payments
│       │   │   ├── library/        # Books, copies, barcode circulation, fines
│       │   │   ├── hostel/         # Buildings, rooms, allocations, mess plans
│       │   │   └── transport/      # Vehicles, routes, stops, passes
│       │   └── workers/            # Celery/ARQ async tasks & cron schedules
│       └── alembic/                # PostgreSQL migrations
│
├── docker-compose.yml              # Local Postgres, Redis, MinIO (S3), API, Web
└── .github/workflows/ci.yml        # Ruff, mypy, pytest, ESLint, Next.js build
```

---

## Licensing & IP Ownership

- **Backend**: FastAPI (MIT), SQLAlchemy (MIT), Alembic (MIT), Pydantic (MIT), Celery/ARQ (BSD/MIT).
- **Frontend**: Next.js (MIT), React (MIT), Tailwind CSS (MIT), shadcn/ui (MIT).
- **Database & Infra**: PostgreSQL (PostgreSQL License — permissive), Redis/Valkey (BSD-3-Clause).
- **Result**: **Zero GPL dependencies.** You own 100% of the source code and can sell it as SaaS, enterprise licenses, or white-label deployments.
