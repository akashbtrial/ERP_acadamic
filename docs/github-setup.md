# GitHub & Frappe Deployment Guide

This guide explains how to connect this repository to GitHub and bootstrap the working Frappe + `frappe/education` + `edu_erp` stack when you are ready to build.

---

## 1. Connect This Repository to GitHub

From this workspace directory (`ERP_Acc`):

```bash
git init
git add .
git commit -m "docs: add School & College ERP architecture and Frappe DocType schema"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

---

## 2. Prerequisites for Running Frappe Locally

Frappe Framework (v15) requires:
- **Option A (Recommended): Docker Desktop** (runs MariaDB, Redis, Python 3.11+, Node 18+, and Frappe containers cleanly on macOS)
- **Option B (Native macOS `frappe-bench`)**:
  - Homebrew, Python 3.10+ (macOS system Python 3.9 is not supported for Frappe v15), Node.js 18+, Yarn, MariaDB 10.6+, Redis, `wkhtmltopdf`, and `pip install frappe-bench`.

---

## 3. Scaffolding the Custom `edu_erp` App (with `bench`)

Once `frappe-bench` is initialized:

```bash
# 1. Initialize bench with Frappe v15
bench init frappe-bench --frappe-branch version-15
cd frappe-bench

# 2. Get official Frappe Education app
bench get-app education --branch version-15

# 3. Create (or clone) your custom app from GitHub
bench new-app edu_erp
# (Or: bench get-app https://github.com/<your-username>/<your-repo>.git)

# 4. Create a new site and install apps
bench new-site school.localhost
bench --site school.localhost install-app education
bench --site school.localhost install-app edu_erp

# 5. Start development server
bench start
```

---

## 4. Recommended Implementation Order

1. **Base Setup**: Configure `Education Settings`, `Academic Year`, `Academic Term`, `Grading Scale`, and `Fee Category`.
2. **Fixtures & Custom Fields**: Export `edu_erp` Custom Fields on `Student Applicant`, `Student`, `Program`, `Course`, `Assessment Result`, and `Fees`.
3. **Custom Modules**: Build `library`, `hostel`, and `transport` DocTypes inside `edu_erp`.
4. **Hooks & Automation**: Implement `doc_events` (admission conversion, CGPA calculation, no-dues check) and `scheduler_events` (overdue fines, attendance shortage alerts).
5. **Print Formats & Portal**: Build Jinja PDF Print Formats (ID Card, Fee Receipt, Report Card, College Transcript) and Student/Parent Portal views.
