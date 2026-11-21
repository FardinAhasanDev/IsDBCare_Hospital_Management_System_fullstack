# IsDBCare Hospital Management System (HMS)

Full-stack Hospital Management System built with **Angular 21**, **ASP.NET Core 9 Web API**, and **SQL Server**.

## Project Structure

- `Hospital_Database/` — SQL Server schema, stored procedures, migration helpers, and verified seed scripts
- `Hospital_Management_API/` — ASP.NET Core 9 Web API (EF Core 9, ASP.NET Identity + JWT Auth, Dapper, Swagger)
- `Hospital_Frontend/` — Angular 21 SPA (Bootstrap 5, Chart.js, English & Bangla UI support)

## Core Modules

- Authentication & Role-Based Access Control (Admin, Doctor, Receptionist, Accountant, Lab Technician, Pharmacist, Patient)
- Departments, Doctors & Schedules
- Patients & Appointments (with queue tokens)
- Medical Records, Diagnoses & Prescriptions
- Pharmacy (Medicines, Stock, Orders)
- Laboratory (Tests, Orders, Results, Payment Tracking)
- Billing & Payments (Auto-populated eligible appointment & lab charges, invoices, revenue analytics)
- Ward, Room & Bed Allocation
- Notifications & Audit Logs

## Setup & Running Locally

### 1. Database (SQL Server / SSMS)
1. Create database `HMS_DB` in SQL Server.
2. Run `Hospital_Database/HMS_Full_Database_And_StoredProcedures.sql`.
3. (Optional) Run `Hospital_Database/HMS_Bangladesh_Verified_Seed.sql` for sample data.

### 2. Backend API (.NET 9)
1. Copy `Hospital_Management_API/Hospital_Management_API/appsettings.Example.json` to `appsettings.json` and set your SQL Server connection string (`ConnectionStrings:con`) and `JwtSettings:SecretKey`.
2. Run the API:
   ```powershell
   dotnet run --project Hospital_Management_API/Hospital_Management_API/Hospital_Management_API.csproj --urls "http://localhost:5169"
   ```

### 3. Frontend (Angular 21)
```powershell
cd Hospital_Frontend
npm install
npm start
```
Open `http://localhost:4200` in your browser.
