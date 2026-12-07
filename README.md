# JKLU SUGAM – Campus Accessibility Issue Tracker

**Making JKLU's campus more accessible, one reported issue at a time.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-jklu--sugam.vercel.app-blue)](https://jklu-sugam.vercel.app)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-336791)](https://supabase.com/)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-61DAFB)](https://react.dev/)

**Live Application:** https://jklu-sugam.vercel.app  
**GitHub Repository:** https://github.com/Padmini0/campus-accessibility-tracker

---

## 1. About the Project

JKLU SUGAM is a campus accessibility issue reporting and management system developed for **JK Lakshmipat University, Jaipur**.

The project addresses a practical problem: accessibility-related issues on a campus can go unnoticed, remain unresolved, or lack a transparent mechanism for tracking their progress.

For example:
- A ramp may require maintenance.
- An elevator may stop functioning.
- An accessible washroom may be unavailable.
- A tactile pathway or handrail may need repair.
- An accessibility facility may be missing from a particular campus location.

JKLU SUGAM provides a centralized platform where these problems can be reported, assigned to the appropriate staff, tracked through different stages and verified after resolution.

The goal is not just to report problems, but to make their resolution **organized, accountable and trackable**.

## 2. The Problem We Are Solving

Without a centralized system, accessibility complaints can be difficult to track.

JKLU SUGAM addresses the following challenges:

| Existing challenge | How JKLU SUGAM addresses it |
|---|---|
| Issues are reported through scattered channels | Centralized issue reporting |
| No clear responsibility for complaints | Admin assigns issues to staff |
| Difficult to track progress | Status-based issue tracking |
| No structured urgency system | Four-level priority classification |
| No record of previous status changes | Automatic issue history |
| Resolution may not be properly checked | Separate verification mechanism |

## 3. User Roles

The application supports three distinct roles.

### PERSON
Students, faculty members and other campus users can:
- Log in to their account.
- Report accessibility-related issues.
- Select the affected campus location.
- Provide issue descriptions and severity.
- View their reported issues.
- Track issue status and progress.

### STAFF
Assigned staff members can:
- Log in to their accounts.
- View issues assigned to them.
- Track their assigned responsibilities.
- Update issue status as work progresses.

### ADMIN
Administrators can:
- View reported issues across the campus.
- Assign issues to appropriate staff members.
- Monitor issue progress.
- Manage the resolution and verification process.
- Review issue history.

## 4. Issue Management Workflow

The central workflow of JKLU SUGAM is:

1. A PERSON reports an accessibility issue.
2. The issue is saved in the PostgreSQL database with an initial status of `Open`.
3. The ADMIN reviews the issue and assigns it to a STAFF member.
4. The issue status changes to `Assigned`.
5. STAFF updates the status to `In Progress` while working on it.
6. Once the work is completed, the status becomes `Resolved`.
7. ADMIN verifies the reported resolution.
8. The verification outcome is recorded separately.

**Verification outcomes:**
- Successfully Resolved
- Partially Resolved
- Not Fixed

Every status change is automatically recorded in the issue history table using a database trigger.

## 5. Priority Classification

Issues are classified into four priority levels.

| Priority | Response target |
|---|---:|
| Critical | 4 hours |
| High | 24 hours |
| Medium | 72 hours |
| Low | 168 hours |

These response targets are maintained in the `PRIORITY` table and referenced by issues through `priority_id`.

## 6. Technology Stack

| Technology | Purpose |
|---|---|
| React | Frontend user interface |
| TypeScript | Type-safe application development |
| Vite | Development server and build tool |
| Tailwind CSS | Interface styling |
| Supabase | Backend-as-a-Service platform |
| PostgreSQL | Relational database |
| Supabase Auth | User authentication |
| SQL | Database queries and operations |
| PL/pgSQL | Database functions and triggers |
| Row Level Security (RLS) | Database-level access control |
| Git and GitHub | Version control |
| Vercel | Application deployment |

### Why PostgreSQL and Supabase?

The project uses Supabase, which provides PostgreSQL as its relational database.

Supabase was selected because it provides:
- A managed PostgreSQL database.
- Built-in authentication.
- Database APIs.
- Row Level Security.
- Support for SQL functions and triggers.

This allowed us to integrate database operations and authentication without building a separate backend server from scratch.

## 7. Database Design

The project uses **nine application tables** in PostgreSQL.

| Table | Purpose |
|---|---|
| `PERSON` | Stores information about people reporting issues |
| `STAFF` | Stores staff member details |
| `ADMIN` | Stores administrator profiles |
| `LOCATION` | Stores campus buildings, floors and areas |
| `ACCESSIBILITY_FEATURE` | Stores accessibility facilities and their availability |
| `PRIORITY` | Stores priority levels and response targets |
| `ISSUE` | Stores reported accessibility issues |
| `ISSUE_HISTORY` | Maintains a record of issue status changes |
| `VERIFICATION` | Stores administrator verification results |

Supabase Auth maintains authentication records separately from these nine application tables.

### Important Relationships

- One PERSON can report multiple ISSUES.
- One LOCATION can have multiple ISSUES.
- One LOCATION can contain multiple ACCESSIBILITY_FEATURES.
- One ACCESSIBILITY_FEATURE can be associated with multiple ISSUES.
- One PRIORITY can be assigned to multiple ISSUES.
- One STAFF member can handle multiple ISSUES.
- One ISSUE can have multiple ISSUE_HISTORY records.
- One ISSUE can have associated VERIFICATION records.

### Primary Keys and Foreign Keys

Primary keys uniquely identify records.

Foreign keys connect related tables and maintain referential integrity.

Examples:
- `person_id` in ISSUE references PERSON.
- `location_id` in ISSUE references LOCATION.
- `priority_id` in ISSUE references PRIORITY.
- `staff_id` in ISSUE references STAFF.
- `issue_id` in ISSUE_HISTORY references ISSUE.

The `feature_id` and `staff_id` in ISSUE can be NULL when a feature is not linked or an issue has not yet been assigned.

## 8. Database Normalization

The database schema follows the principles of **First Normal Form (1NF), Second Normal Form (2NF) and Third Normal Form (3NF)**.

### 1NF – First Normal Form
- Each column stores atomic values.
- Separate attributes such as building, floor and area are maintained in separate columns.
- Repeating groups and multiple values in a single field are avoided.

### 2NF – Second Normal Form
- The tables satisfy 1NF.
- Non-key attributes depend on their complete primary key.
- The tables primarily use single-column primary keys, avoiding partial dependencies.

### 3NF – Third Normal Form
- The tables satisfy the principles of 2NF.
- Non-key attributes are organized to avoid unnecessary transitive dependencies.
- For example, priority names and response-hour values are maintained in PRIORITY instead of being repeatedly stored in ISSUE.

**Benefits:** Reduced redundancy, fewer insertion/update/deletion anomalies and improved consistency.

## 9. Important DBMS Concepts Implemented

This project demonstrates practical use of several database concepts.

### A. SQL Operations

The application uses standard SQL operations:

- `CREATE TABLE` – Creating database tables.
- `INSERT` – Reporting issues and storing verification records.
- `SELECT` – Retrieving issues and related information.
- `UPDATE` – Updating issue statuses.
- `JOIN` – Combining data from related tables.
- `ALTER TABLE` – Modifying table definitions and enabling security settings.

### B. Joins

JOIN operations combine related records.

For example, an issue can be retrieved along with the reporter's name and the affected location.

```sql
SELECT
    i.issue_id,
    i.category,
    i.status,
    p.name AS reported_by,
    l.building,
    l.area
FROM issue i
JOIN person p
    ON i.person_id = p.person_id
JOIN location l
    ON i.location_id = l.location_id;
```

### C. Stored Function / RPC

The project uses a PostgreSQL function called `admin_assign_issue`.

Its responsibilities include:
- Checking whether the authenticated user is an administrator.
- Assigning an issue to a staff member.
- Changing the issue status to `Assigned`.
- Raising an exception if the user is not authorized or the issue does not exist.

The frontend invokes this function through Supabase RPC.

### D. Triggers

The project implements a trigger named `issue_status_history_trigger`.

Whenever an issue's status changes, the trigger automatically inserts a record into `ISSUE_HISTORY`.

It records:
- Issue ID.
- Previous status.
- New status.
- Authenticated user's UUID.
- Date and time of the change.

This provides an automatic audit trail without requiring the frontend to manually insert history records.

### E. Row Level Security (RLS)

RLS is used to restrict database access according to authenticated users and their roles.

Examples:
- PERSON can access their own issues.
- STAFF can access issues assigned to them.
- ADMIN can access issues across the application.
- Staff and administrators have different permissions for updating issue statuses.

This adds database-level protection in addition to frontend role-based navigation.

## 10. Authentication and Access Control

Supabase Auth handles login using email and password.

After authentication, the application identifies the user's corresponding profile in PERSON, STAFF or ADMIN using `auth_user_id`.

This UUID connects the application profile with the Supabase authentication account.

The application uses role-based dashboards, while RLS policies enforce access restrictions at the database level.

## 11. Application Setup

Follow these steps to run JKLU SUGAM locally.

### Prerequisites
- Node.js and npm.
- Git.
- A Supabase account.
- Access to the project's Supabase database and authentication configuration.

### Step 1: Clone the repository

```bash
git clone https://github.com/Padmini0/campus-accessibility-tracker.git
```

### Step 2: Navigate to the project

```bash
cd campus-accessibility-tracker
```

### Step 3: Install dependencies

```bash
npm install
```

### Step 4: Configure environment variables

Create a `.env` file in the project root.

Add the Supabase project URL and publishable/anon key using the variable names expected by the project's Supabase client configuration.

For example:

```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_publishable_or_anon_key
```

Use the exact environment variable names expected by the existing source code. Never expose a Supabase service-role key in frontend code.

### Step 5: Start the development server

```bash
npm run dev
```

Open the local URL displayed in the terminal, usually:

```text
http://localhost:5173
```
LOGIN CREDENTIALS

student
anshikapandey@jklu.edu.in
anshika123

admin
padmini@jklu.edu.in
padmini123

staff
nandinimittal@jklu.edu.in
nandini123


**Note:** The application also requires the corresponding Supabase database schema, SQL functions, triggers, RLS policies and authentication configuration to be set up.

## 12. Deployment

The frontend is deployed using Vercel and connects to the Supabase PostgreSQL backend.

**Live Project:** https://jklu-sugam.vercel.app

The deployed application requires the appropriate Supabase environment variables to be configured in Vercel.

## 13. Current Scope and Limitations

JKLU SUGAM is designed around accessibility issue reporting, assignment, tracking and verification.

Some current implementation boundaries include:

- The platform depends on users reporting issues accurately.
- Response targets are maintained as priority benchmarks; they do not independently guarantee resolution within those times.
- Issue images can be previewed in the application, but persistent image storage is not currently implemented through Supabase Storage.
- The system currently focuses on issue management rather than automated detection of accessibility problems.
- The accuracy of issue status and verification depends on the users and administrators updating records appropriately.

## 14. Future Scope

Possible improvements include:

- Supabase Storage integration for permanent issue image uploads.
- Notifications for new assignments and status changes.
- Automated alerts when priority response targets are exceeded.
- Analytics dashboards showing frequently reported campus locations.
- Accessibility audit reports for campus facilities.
- Maps showing reported accessibility issues across campus.
- Mobile-friendly reporting and tracking.

## 15. Learning Outcomes

Through JKLU SUGAM, we applied important DBMS concepts to a real-world campus problem:

- Entity Relationship Modelling.
- Relational database design.
- Primary and foreign key constraints.
- Database normalization.
- SQL CRUD operations.
- Multi-table JOIN queries.
- Stored functions and RPC.
- Triggers and audit history.
- Transactions and data consistency concepts.
- Authentication and Row Level Security.
- Frontend-database integration.

The project demonstrates how a relational database can support a practical, multi-user application with structured data, controlled access and traceable operations.

---

## Project Information

**Project Name:** JKLU SUGAM – Campus Accessibility Issue Tracker  
**Institution:** JK Lakshmipat University, Jaipur  
**Project Domain:** Database Management Systems  
**Database:** PostgreSQL (Supabase)  
**Repository:** [Padmini0/campus-accessibility-tracker](https://github.com/Padmini0/campus-accessibility-tracker)  
**Live Application:** [JKLU SUGAM](https://jklu-sugam.vercel.app)

**Built to make campus accessibility issues easier to report, manage and resolve.**
