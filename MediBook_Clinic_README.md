# MediBook Clinic
Doctor Appointment Booking System — Final Project

## Project Overview

MediBook Clinic is a full-stack doctor appointment booking application. Patients can discover doctors and specialties, register and sign in, select available appointment slots, book a visit, and view their appointments. The administration interface displays clinic statistics and provides screens for managing doctors, specialties, schedules, patients, and appointments.

**Technology stack**
- Frontend: Angular, TypeScript, HTML, CSS
- APIs: ASP.NET Core Web API (.NET 8 / C#)
- Authentication: Separate ASP.NET Core authentication service using JWT and BCrypt password hashing
- Database: Oracle Database (SQL schema and PL/SQL package source files)

## Submission Contents

The Google Drive submission is organized as follows:

```text
MediBook_Clinic_Final_Submission/
├── 01_Database_SQL/           # Database creation SQL, sample data, ERD, relational schema, package source
├── 02_Backend_API/            # MediBook.Api and MediBook.Authentication source archives
├── 03_Frontend_Angular/       # Angular source archive
├── 04_Team_Work_Distribution/ # Team contribution report
├── 05_Screenshots/            # Application screenshots and test evidence
└── 06_Presentation/           # Final PowerPoint presentation
```

The source archives should exclude `node_modules`, `dist`, `.angular`, `bin`, `obj`, `.vs`, and other generated build files. The solution (`.sln`) and project (`.csproj`) files should remain included.

## Prerequisites

- Windows PowerShell or another terminal
- Node.js and npm (compatible with the supplied Angular project)
- .NET 8 SDK
- Oracle Database and a database user with the permissions required by the schema
- Access to the database scripts in `01_Database_SQL`
- Local HTTPS development certificates trusted for ASP.NET Core (`dotnet dev-certs https --trust` if needed)

## Configuration Before Running

1. Extract the frontend and both backend ZIP files into **separate** local folders.
2. Set up Oracle and execute the appropriate SQL creation/sample-data scripts **only on a clean development schema**. **Do not rerun them against a populated database** without reviewing the scripts for destructive or conflicting operations.
3. Configure the Oracle connection strings for both backend services using local configuration, environment variables or .NET user secrets. Do **not** place real credentials in shared archives.
4. Configure the JWT signing secret securely for **both** backend services. Both services must use compatible signing keys, issuer and audience settings. The project uses the environment variable `JWT_KEY`; the secret must be a valid Base64-encoded key with adequate entropy. Do not share the secret in logs, screenshots, source control or Drive.
5. Confirm each project's `Properties/launchSettings.json` and `appsettings*.json` settings. The localhost URLs below reflect the local integration setup and may differ on another computer.
6. If applicable, run the Oracle package scripts separately, checking their compilation status and any required grants. **Package source files are included, but successful deployment in every schema has not been verified.**

## Run the Application (Local Development)

Open **three separate PowerShell windows** and keep them open during the demo.

### A. Authentication API

From the directory containing the `MediBook.Authentication.csproj` file:

```powershell
cd "PATH_TO\MediBook.Authentication"
dotnet run --launch-profile https
```

Local integration endpoint (if the profile uses the same port):
- `https://localhost:7229`
- Optional Swagger UI (development mode, if enabled): `https://localhost:7229/swagger`

### B. Main Backend API

From the directory containing the `MediBook.Api.csproj` file:

```powershell
cd "PATH_TO\MediBook.Api"
dotnet run --launch-profile https
```

Local integration endpoint (if configured):
- `https://localhost:7157`
- Swagger UI in development (if enabled): `https://localhost:7157/swagger`

### C. Angular Frontend

From the directory containing `package.json`:

```powershell
cd "PATH_TO\Angular_Project"
npm.cmd install
npm.cmd start
```

Open: `http://localhost:4200`

> **PowerShell note:** `npm.cmd` is used because some Windows PowerShell execution policies block unsigned `npm.ps1` scripts. This does not require changing the execution policy.
>
> If `ng` is not recognized, dependencies may be missing; run `npm.cmd install` from the Angular project's root and try again.

## Local App Pages

- Home — `http://localhost:4200/`
- Doctors — `http://localhost:4200/doctors`
- Patient registration — `http://localhost:4200/register`
- Patient login — `http://localhost:4200/login`
- Book appointment — `http://localhost:4200/appointment-booking`
- My appointments — `http://localhost:4200/my-appointments`
- Admin login — `http://localhost:4200/admin-login`
- Admin dashboard — `http://localhost:4200/admin/dashboard`
- Doctor management — `http://localhost:4200/admin/doctors`
- Patient management — `http://localhost:4200/admin/patients`
- Specialty management — `http://localhost:4200/admin/specialties`
- Schedule management — `http://localhost:4200/admin/schedules`
- Appointment management — `http://localhost:4200/admin/appointments`

Some routes require authentication and may redirect or display an authorization message.

## Demonstrated Functionality

The following were observed during the local integration work:
- Angular production build completed successfully (CSS budget warnings were reported).
- Main ASP.NET Core API `dotnet build` completed successfully.
- Patient registration and login were tested.
- A patient successfully created an appointment, receiving a unique booking reference.
- The booking appeared in the patient-facing **My Appointments** page and the **Admin Dashboard** (test booking ID `81`).
- The **My Appointments** page displayed a login-required message when opened without a patient session.
- Administrative interfaces displayed doctors, schedules, specialties, and appointment records, including status controls.

## Known Limitations and Follow-up Improvements

The instructor's evaluation feedback was reviewed and used to guide targeted improvements; not every recommendation was implemented throughout the complete system.

- A complete reorganization into **Onion Architecture** remains outstanding.
- Use of Oracle Packages/Stored Procedures is not consistent throughout all backend controllers; package compilation/deployment in the current database schema was not fully verified.
- The final patient cancellation workflow was **not retested**; booking `81` was retained as demonstration data.
- Cross-account authorization testing between **two signed-in patients** was **not completed**. The logged-out page check does not by itself establish full access-control enforcement.
- Comprehensive edge-case, concurrency, and regression testing was not completed.
- A standalone Doctor Details and Booking Confirmation page should be checked against the assignment specification; a booking-success message was demonstrated in the existing booking workflow.

## Verification Commands

Run from the appropriate project root:

```powershell
# Angular
npm.cmd run build

# ASP.NET Core — each backend project separately
dotnet build
```

## Security and Privacy Notes

- Never upload real Oracle passwords, JWT signing secrets or production data.
- Use separate development credentials and local secret storage; rotate any secrets that were inadvertently shared.
- Do not include personal patient information or authentication tokens in public-facing screenshots.
- Keep the Drive submission as **Viewer** access unless editing rights are expressly required.

## Academic Delivery Notes

This README explains how to run the supplied source locally. The final grading criteria are defined by the course's official **Final Project #20: Doctor Appointment Booking System** document. The README is an optional supporting document and does not replace any mandatory source code, database script, ERD, screenshot, or PowerPoint deliverable.
