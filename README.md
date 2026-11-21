<div align="center">

# 🏥 IsDBCare Hospital Management System

### Enterprise Hospital & Diagnostic ERP · ASP.NET Core 9 Web API + Angular 21 + React 19 + SQL Server

**A full-stack, bilingual (English / বাংলা) hospital and diagnostic center management platform featuring a React 19 public hospital portal seamlessly integrated with a signal-based Angular 21 clinical & administrative ERP dashboard, backed by an ASP.NET Core 9 Web API (EF Core 9 + Dapper + ASP.NET Identity JWT) and SQL Server.**

[![.NET](https://img.shields.io/badge/.NET-9.0-512BD4?logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/)
[![ASP.NET Core](https://img.shields.io/badge/ASP.NET_Core-Web_API-512BD4)](https://learn.microsoft.com/aspnet/core/web-api/)
[![EF Core](https://img.shields.io/badge/EF_Core-9.0-512BD4)](https://learn.microsoft.com/ef/core/)
[![Dapper](https://img.shields.io/badge/Dapper-2.1-0078D4)](https://github.com/DapperLib/Dapper)
[![SQL Server](https://img.shields.io/badge/SQL_Server-HMS__DB-CC2927?logo=microsoftsqlserver&logoColor=white)](https://learn.microsoft.com/sql/sql-server/)
[![Angular](https://img.shields.io/badge/Angular-21_Standalone-DD0031?logo=angular&logoColor=white)](https://angular.dev/)
[![React](https://img.shields.io/badge/React-19_TSX-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![JWT Auth](https://img.shields.io/badge/Auth-ASP.NET_Identity_%2B_JWT-000000?logo=jsonwebtokens&logoColor=white)](https://jwt.io/)
[![Swagger](https://img.shields.io/badge/Swagger-OpenAPI-85EA2D?logo=swagger&logoColor=black)](https://swagger.io/)

[**Overview**](#-overview) · [**Screenshots**](#-screenshots) · [**Key Features**](#-key-features) · [**Tech Stack**](#-technology-stack) · [**Architecture**](#-architecture) · [**Getting Started**](#-getting-started) · [**API Reference**](#-api-reference)

</div>

---

## 📖 Overview

**IsDBCare Hospital Management System (HMS)** is a comprehensive full-stack healthcare ERP and patient portal designed around real Bangladeshi hospital workflows. It combines a public-facing hospital website (departments, specialist doctor directory, transparent diagnostic lab pricing, online serial booking, and health tips) with a role-based internal clinical and operations dashboard.

The backend is powered by **ASP.NET Core 9 Web API**, combining **Entity Framework Core 9** for transactional domain persistence and **ASP.NET Core Identity** (with JWT access + refresh tokens) with **Dapper** and **SQL Server stored procedures** for high-performance reporting and dashboards.

On the frontend, the application uses a **hybrid Angular 21 + React 19 architecture**:
- **React 19 (`TSX`)** powers the interactive **Public Hospital Portal** (Hero Slideshow, About, Departments, Specialist Doctors, Diagnostic Price Catalog, Services, Gallery, Health Tips, Modals, and Footer), mounted cleanly via `react-dom/client` (`createRoot`) through a typed bridge (`mountReactHome.tsx`).
- **Angular 21** powers the host shell, authentication guards, HTTP JWT interceptors, and the complete **Role-Based Clinical & Financial ERP Dashboard** using standalone components, Signals, `computed` state, Reactive Forms, Chart.js analytics, dark/light themes, and full **English / বাংলা (Bangla)** localization.

> **Project scope:** This repository is an IsDB-BISEW final full-stack portfolio project demonstrating end-to-end enterprise architecture with ASP.NET Core 9, SQL Server, Angular 21, and React 19.

---

## 📸 Screenshots

### 1. Public Hospital Portal & Bilingual Hero Banner
<div align="center">

![Public Portal Hero Banner](screenshots/Screenshot%202026-11-21%20125433.png)

</div>

### 2. Specialized Medical Departments Directory
<div align="center">

![Medical Departments Directory](screenshots/Screenshot%202026-11-21%20125453.png)

</div>

### 3. Specialist Physicians & Surgeons Directory (Fees, Schedules & Online Serial Booking)
<div align="center">

![Doctors Panel & Serial Booking](screenshots/Screenshot%202026-11-21%20125520.png)

</div>

### 4. Transparent Diagnostic & Pathology Lab Test Price Catalog
<div align="center">

![Lab Test & Diagnostic Pricing](screenshots/Screenshot%202026-11-21%20125546.png)

</div>

### 5. Health Tips & Visitor Portal
<div align="center">

![Health Tips & Footer](screenshots/Screenshot%202026-11-21%20125659.png)

</div>

### 6. Role-Based Clinical & Financial ERP Dashboard
<div align="center">

![Admin & Operations Dashboard](screenshots/Screenshot%202026-11-21%20125746.png)

</div>

---

## ✨ Key Features

| Module | Capabilities |
| :--- | :--- |
| **Authentication & RBAC** | ASP.NET Core Identity with JWT Bearer authentication, refresh token rotation, and 7 role policies (`Admin`, `Doctor`, `Receptionist`, `Accountant`, `LabTechnician`, `Pharmacist`, `Patient`). |
| **Public Hospital Portal (React 19)** | Built with modular React 19 `.tsx` components mounted inside Angular via `createRoot` bridge — featuring hero carousel, specialized departments, searchable consultant directory with schedules & fees, diagnostic test price catalog, gallery, health tips, and online serial booking. |
| **Bilingual UI & Theme** | Instant toggle between **English (`EN`)** and **বাংলা (`BN`)** including Bangla numerals (`BnNumberPipe`), plus persistent Light/Dark mode. |
| **Doctors & Schedules** | Manage doctor profiles (English & Bangla names, BMDC registration, degrees, consultation & follow-up fees, profile photos) and weekly visiting schedules. |
| **Patients & Appointments** | Register patients with auto-generated codes (`PAT-xxxx`), book appointments (`New`, `FollowUp`, `Emergency`), issue daily doctor queue tokens, and track visit statuses. |
| **Clinical & Medical Records** | Record patient vitals, chief complaints, ICD diagnoses (`Primary`, `Secondary`, `Differential`), clinical notes, and digital prescriptions with dosage instructions. |
| **Laboratory & PDF Reports** | Manage diagnostic catalog (`LabTests`), create multi-test `LabOrders` (`LabOrderItems`), track sample collection & processing, enter results with abnormal flags, and generate downloadable PDF lab reports. |
| **Pharmacy & Inventory** | Manage medicine categories, generic/brand catalogs, batch-level stock (`MedicineStocks`), low-stock & expiry alerts, and prescription dispensing (`PharmacyOrders`). |
| **Smart Billing & Payments** | Auto-populates a selected patient's eligible unbilled appointment consultation fees and individual lab test charges into the invoice modal with atomic server-side validation, discount/VAT calculation, and multi-method payments (`Cash`, `Card`, `bKash`, `Nagad`, `Rocket`, `BankTransfer`). |
| **Ward, Room & Bed Allocation** | Track rooms and beds across general wards, cabins, ICU, and CCU; manage patient admissions, transfers, and discharges. |
| **Analytics & Audit Logs** | Real-time KPI cards, 7-day revenue charts, payment-method breakdowns, in-app notifications, and immutable system audit trails (`AuditLogs`). |

---

## 🧰 Technology Stack

| Layer | Technology |
| :--- | :--- |
| **ERP Frontend (Host App)** | Angular **21.2** (Standalone Components, Signals, `computed`, Reactive Forms, `FormArray`, `inject()`, Lazy-Loaded Feature Routes) |
| **Public Portal (Embedded UI)** | **React 19.3** (`react` + `react-dom/client` `createRoot`, TypeScript `.tsx` components bridged with Angular state, i18n, theme & auth) |
| **UI & Visualization** | Bootstrap **5.3.8**, Bootstrap Icons **1.13**, Chart.js **4.5**, custom SCSS design system with Dark/Light themes & Bilingual i18n |
| **Backend Framework** | ASP.NET Core Web API on **.NET 9.0** (C#) |
| **Data Access (Hybrid)** | **Entity Framework Core 9.0.20** (Code-First entities, LINQ, transactions) + **Dapper 2.1.89** (stored procedures & analytical queries) |
| **Security & Identity** | **ASP.NET Core Identity** (`IdentityDbContext`) + **JWT Bearer Authentication** (`Microsoft.AspNetCore.Authentication.JwtBearer`) |
| **Database** | Microsoft **SQL Server** (`HMS_DB` with tables, views, indexes, and stored procedures) |
| **Serialization & Docs** | `Newtonsoft.Json` (`StringEnumConverter`, reference-loop handling) + **Swashbuckle / Swagger UI** with JWT Bearer support |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U["User / Browser"] --> R["React 19 Public Portal<br/>(TSX via createRoot Bridge)"]
    U --> A["Angular 21 ERP Dashboard<br/>(localhost:4200)"]
    R <-->|Typed HomeBridgeProps| A
    A -->|"HTTPS / REST JSON + JWT"| API["ASP.NET Core 9 Web API<br/>(localhost:5169)"]
    API --> ID["ASP.NET Identity<br/>+ JWT Bearer"]
    API --> EF["EF Core 9 Repositories"]
    API --> DAP["Dapper + Stored Procedures"]
    EF --> DB[("SQL Server<br/>HMS_DB")]
    DAP --> DB
    API --> FS["wwwroot/images &<br/>PrivateStorage/LabReports"]
```

### Core Domain Model

```mermaid
erDiagram
    DEPARTMENT ||--o{ DOCTOR : employs
    DOCTOR ||--o{ DOCTOR_SCHEDULE : has
    PATIENT ||--o{ APPOINTMENT : books
    DOCTOR ||--o{ APPOINTMENT : attends
    APPOINTMENT ||--o| APPOINTMENT_TOKEN : generates
    APPOINTMENT ||--o| MEDICAL_RECORD : produces
    MEDICAL_RECORD ||--o{ DIAGNOSIS : includes
    MEDICAL_RECORD ||--o{ PRESCRIPTION : issues
    PRESCRIPTION ||--o{ PRESCRIPTION_ITEM : contains
    PATIENT ||--o{ LAB_ORDER : requests
    LAB_ORDER ||--o{ LAB_ORDER_ITEM : contains
    LAB_TEST ||--o{ LAB_ORDER_ITEM : defines
    LAB_ORDER ||--o{ LAB_RESULT : yields
    PATIENT ||--o{ BILL : billed_in
    BILL ||--o{ BILL_ITEM : itemizes
    BILL ||--o{ PAYMENT : settled_by
    ROOM ||--o{ BED : houses
    BED ||--o{ BED_ALLOCATION : allocated_to
    PATIENT ||--o{ BED_ALLOCATION : admitted_in
```

### Smart Billing & Charge Reconciliation Flow

1. **Auto-Discovery of Eligible Charges:** When staff select a patient in the **Create New Bill** modal, the Angular app calls `GET /api/billing/patients/{patientId}/eligible-charges`.
2. **Source-Level Filtering:** The API queries unpaid, non-cancelled `Appointments` and individual `LabOrderItems` that are not yet linked to any active (`Status <> 'Cancelled'`) `BillItem`, automatically recommending the appropriate `BillType` (`Appointment`, `LabTest`, or `Combined`).
3. **Atomic Server-Side Validation:** On `POST /api/billing/bills`, the API opens a `Serializable` SQL transaction with `UPDLOCK, HOLDLOCK`, re-verifying patient ownership, authoritative prices (`ConsultationFee` / `LabOrderItem.Price`), and charge availability so two staff members cannot double-bill the same charge concurrently.
4. **Payment Synchronization:** Creating a bill records an `Unpaid` invoice separately from payment; when `POST /api/billing/payments` settles the bill (`Status = Paid`), linked appointments and lab orders are automatically synchronized to `IsPaid = true`.

---

## 📁 Project Structure

```text
IsDBCare_Hospital_Management_System_fullstack/
├── Hospital_Database/                                  # SQL Server schema, seed data & migration scripts
│   ├── HMS_Full_Database_And_StoredProcedures.sql      # Complete database schema + stored procedures
│   ├── HMS_Bangladesh_Verified_Seed.sql                # Verified Bangladeshi clinical seed data (EN/BN)
│   ├── Doctor_UserId_Nullable_Migration.sql            # Doctor UserId nullable schema helper
│   └── Fix_Corrupted_Bangla_Names_SSMS.sql             # Unicode N'...' Bangla name repair script
│
├── Hospital_Management_API/                            # ASP.NET Core 9 Web API solution
│   ├── Hospital_Management_API.sln
│   └── Hospital_Management_API/
│       ├── Controllers/                                # 13 REST Controllers (Auth, Billing, Lab, Pharmacy, etc.)
│       ├── Interface/                                  # Repository & service contracts (15 interfaces)
│       ├── Repository/                                 # EF Core + Dapper repositories & PDF report generator
│       ├── Models/                                     # Domain entities, ApplicationDbContext & DTOs
│       ├── ViewModels/                                 # Auth & Billing analytical view models
│       ├── Migrations/                                 # EF Core migrations
│       ├── wwwroot/images/profiles/                    # Uploaded profile photos
│       ├── Program.cs                                  # DI, Identity, JWT, CORS & Swagger pipeline
│       └── appsettings.Example.json                    # Safe configuration template
│
├── Hospital_Frontend/                                  # Hybrid Angular 21 + React 19 SPA
│   ├── src/app/
│   │   ├── core/                                       # Auth guard, JWT interceptor, API/i18n/theme/toast services
│   │   ├── shared/                                     # Reusable UI components (Modal, StatCard, Pagination, Pipes)
│   │   └── features/                                   # Lazy-loaded feature modules:
│   │       ├── home/                                   # Angular host wrapper (home.ts) + React 19 Public Portal:
│   │       │   └── react/                              # 14 React TSX components (Hero, Departments, Doctors, LabTests, Modals, mountReactHome.tsx)
│   │       ├── public/                                 # Online diagnostic lab report lookup & verification
│   │       ├── auth/                                   # Login & patient registration
│   │       ├── dashboard/                              # Role-aware KPIs, charts & alerts
│   │       ├── appointments/                           # Booking, queue tokens & appointment list
│   │       ├── patients/ & doctors/ & departments/     # Clinical directories & profile management
│   │       ├── medical-records/                        # Vitals, diagnoses & prescriptions
│   │       ├── lab/                                    # Lab test catalog, orders, results & PDF reports
│   │       ├── pharmacy/                               # Medicines, stock batches & prescription orders
│   │       ├── billing/                                # Auto-populated invoices, payments & revenue analytics
│   │       ├── ward/                                   # Rooms, beds & inpatient admissions
│   │       └── users/ & audit-logs/ & notifications/   # Administration & system monitoring
│   ├── angular.json
│   └── package.json
│
├── screenshots/                                        # Application UI screenshots
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

- **.NET 9 SDK**
- **Node.js** (v20+ / LTS) and **npm**
- **Angular CLI**: `npm install -g @angular/cli`
- **Microsoft SQL Server** (Express, Developer, or Standard) & **SSMS**
- **Visual Studio 2022** or **VS Code**

### 1. Clone the repository

```bash
git clone https://github.com/FardinAhasanDev/IsDBCare_Hospital_Management_System_fullstack.git
cd IsDBCare_Hospital_Management_System_fullstack
```

### 2. Set up the SQL Server database

1. Open **SQL Server Management Studio (SSMS)** and connect to your SQL Server instance.
2. Open and execute `Hospital_Database/HMS_Full_Database_And_StoredProcedures.sql` to create the `HMS_DB` database, tables, constraints, and stored procedures.
3. Execute `Hospital_Database/HMS_Bangladesh_Verified_Seed.sql` to populate verified departments, specialist doctors, patients, lab tests, medicines, appointments, and sample billing data.

### 3. Configure & run the Backend API

```bash
cd Hospital_Management_API/Hospital_Management_API
```

Copy `appsettings.Example.json` to `appsettings.json` and update `ConnectionStrings:con` with your SQL Server instance name and a 32+ character `JwtSettings:SecretKey`:

```json
{
  "ConnectionStrings": {
    "con": "Server=YOUR_SQL_SERVER_INSTANCE;Database=HMS_DB;Trusted_Connection=True;TrustServerCertificate=True;MultipleActiveResultSets=True"
  },
  "JwtSettings": {
    "SecretKey": "REPLACE_WITH_A_STRONG_SECRET_KEY_AT_LEAST_32_CHARS",
    "Issuer": "HMS_API",
    "Audience": "HMS_Client",
    "AccessTokenExpirationMinutes": 60,
    "RefreshTokenExpirationDays": 7
  }
}
```

Start the API server:

```bash
dotnet run --urls "http://localhost:5169"
```

The API listens on **http://localhost:5169** and exposes interactive Swagger documentation at **http://localhost:5169/swagger**.

### 4. Run the Angular Frontend

Open a **second terminal**:

```bash
cd Hospital_Frontend
npm install
npm start
```

Open **http://localhost:4200** in your browser.

---

## 🔌 API Reference Summary

Base URL: `http://localhost:5169/api`

| Controller | Base Route | Key Endpoints & Capabilities |
| :--- | :--- | :--- |
| **Auth** | `/api/auth` | `POST /login`, `POST /register`, `POST /refresh-token`, `POST /change-password`, `GET /users` |
| **Department** | `/api/department` | `GET /`, `GET /active`, `GET /with-doctors`, `POST /`, `PUT /{id}`, `DELETE /{id}` |
| **Doctor** | `/api/doctor` | `GET /`, `GET /{id}`, `GET /department/{deptId}`, `GET /{id}/schedules`, `POST /`, `PUT /{id}` |
| **Patient** | `/api/patient` | `GET /`, `GET /{id}`, `GET /code/{code}`, `GET /search`, `POST /`, `PUT /{id}` |
| **Appointment** | `/api/appointment` | `GET /`, `GET /doctor/{id}`, `GET /patient/{id}`, `POST /`, `PUT /{id}/status`, queue tokens |
| **MedicalRecord** | `/api/medicalrecord` | `GET /patient/{id}`, `POST /`, `POST /diagnoses`, `POST /prescriptions` |
| **Lab** | `/api/lab` | `GET /tests`, `GET /orders`, `POST /orders`, `PUT /orders/{id}/status`, `PUT /orders/{id}/payment`, `POST /results`, `GET /orders/{id}/report-pdf` |
| **Pharmacy** | `/api/pharmacy` | `GET /medicines`, `GET /stock/low`, `GET /stock/expiring`, `POST /medicines`, `POST /stock`, `POST /orders` |
| **Billing** | `/api/billing` | `GET /dashboard`, `GET /bills`, `GET /patients/{patientId}/eligible-charges`, `POST /bills`, `POST /payments`, revenue reports |
| **Ward** | `/api/ward` | `GET /rooms`, `GET /beds`, `GET /allocations/active`, `POST /allocations` (admit), `PUT /allocations/{id}/discharge` |
| **Notification** | `/api/notification` | `GET /user/{userId}`, `PUT /{id}/read`, `PUT /user/{userId}/read-all` |
| **AuditLog** | `/api/auditlog` | `GET /`, `GET /entity/{entityName}/{entityId}` |

---

## 🧠 Concepts Demonstrated

- **Hybrid Angular 21 + React 19 Integration:** Embedding a 14-component **React 19 (`.tsx`)** public portal cleanly inside an **Angular 21** host shell via `react-dom/client` (`createRoot`) with reactive prop synchronization (`HomeBridgeProps`) for auth, theme, bilingual state, and live API data.
- **Hybrid ORM Architecture:** Combining **EF Core 9** (`IdentityDbContext`, navigation properties, soft-delete global query filters) with **Dapper** and SQL Server stored procedures (`sp_GetBillingDashboard`, `sp_GetBillDetails`, `sp_GetUnpaidBills`) for fast analytical queries.
- **Concurrency-Safe Transactional Billing:** `IsolationLevel.Serializable` transactions with `UPDLOCK, HOLDLOCK` prevent race conditions and double-billing when multiple staff members invoice patient charges simultaneously.
- **Modern Angular 21 Architecture:** 100% standalone components, signal-based state management (`signal`, `computed`), race-condition-safe HTTP request sequencing on rapid patient switching, and dynamic `FormArray` invoice builders.
- **Bilingual Localization & Unicode Data Integrity:** Runtime English/Bangla translation dictionary, custom `BnNumberPipe`, and end-to-end `NVARCHAR` Unicode handling across SQL Server, Dapper/EF Core, and Angular.
- **Server-Side PDF Generation & File Handling:** Dynamic diagnostic lab report PDF generation and multipart profile image uploads.

---

## 🔐 Security & Configuration Notes

1. **Secrets Management:** `appsettings.json` is excluded via `.gitignore` so local connection strings and JWT signing keys are never committed. Use `appsettings.Example.json` as a template.
2. **Role-Based Authorization:** Every controller action is guarded with `[Authorize]` and role policies (`Admin`, `Doctor`, `Receptionist`, `Accountant`, `LabTechnician`, `Pharmacist`, `Patient`).
3. **Soft-Delete Protection:** Core clinical entities (`User`, `Patient`, `Doctor`, `Department`, `Medicine`, `LabTest`) use global EF Core query filters (`!IsDeleted`) to preserve historical referential integrity.

---

## 👨‍💻 Author

**Fardin Ahasan**  
GitHub: [@FardinAhasanDev](https://github.com/FardinAhasanDev)

---

<div align="center">

**IsDBCare Hospital Management System** · Built with ASP.NET Core 9, SQL Server, Angular 21, and React 19.

⭐ If you find this project helpful, consider giving the repository a star!

</div>
