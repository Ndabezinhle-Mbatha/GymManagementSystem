# UKZN Sport – Gym Management System (Desktop)

A Windows Forms desktop application for managing a gym: members, memberships, payments, training sessions, complaints, and reports. Built with **C#**, **.NET Framework 4.7.2**, **SQL Server** and **Crystal Reports**.

A web version of this system is available in the [GymWebApplication](https://github.com/Ndabezinhle-Mbatha/GymWebApplication) repository.

## Features

- Staff login with role-based dashboards (**Manager**, **Trainer**, **Receptionist**)
- Password reset
- Register members and staff, update member details
- Membership plans and paid-plan registration
- Payment capture
- Training session booking, trainer availability, and trainer schedules
- Complaint handling
- Notifications to members
- **Crystal Reports** for members, trainers, payments, sessions, complaints, and training schedules

## Screenshots

| | |
|---|---|
| **Login** (role selection)<br>![Login](screenshots/01-login.png) | **Reset password**<br>![Reset password](screenshots/02-reset-password.png) |
| **Manager dashboard**<br>![Manager dashboard](screenshots/03-manager-dashboard.png) | **Membership plans**<br>![Membership plans](screenshots/04-membership-plans.png) |
| **Trainer dashboard**<br>![Trainer dashboard](screenshots/05-trainer-dashboard.png) | **Trainer availability**<br>![Trainer availability](screenshots/06-trainer-availability.png) |
| **Trainer sessions**<br>![Trainer sessions](screenshots/07-trainer-sessions.png) | **Receptionist dashboard**<br>![Receptionist dashboard](screenshots/08-receptionist-dashboard.png) |

## Tech stack

| Layer | Technology |
|---|---|
| UI | Windows Forms (MDI) |
| Language | C# |
| Framework | .NET Framework 4.7.2 |
| Database | SQL Server (ADO.NET, typed DataSet) |
| Reporting | SAP Crystal Reports for Visual Studio |

## Project structure

```
Gym Management System.sln
GymResources/                    # icons and images
Gym Management System/
├── LoginForm, ResetPasswordForm
├── Receptionist*, Trainer*, PaidPlanManager*   # role dashboards
├── RegisterMember, RegisterStaff, UpdateMemberDetails
├── BookTrainingSessions, PaymentForm, MembershipPlan, Complaints
├── *CrystalReport*, *ReportViewer*             # reports
└── App.config                                  # connection string (placeholder)
```

## Getting started

### Requirements
- Visual Studio 2022 or later with the **.NET desktop development** workload
- .NET Framework 4.7.2 targeting pack
- **SAP Crystal Reports for Visual Studio** (runtime and designer) to build and view reports
- Access to a SQL Server instance

### Setup

1. Clone the repo and open `Gym Management System.sln`.
2. Restore NuGet packages (right-click the solution → **Restore NuGet Packages**).
3. Replace the placeholders in **both** files with your own SQL Server details:
   - `Gym Management System/App.config`
   - `Gym Management System/Properties/Settings.settings`

   ```
   Data Source=YOUR_SQL_SERVER;Initial Catalog=YOUR_DATABASE;User ID=YOUR_DB_USER;Password=YOUR_DB_PASSWORD;TrustServerCertificate=True
   ```
   **Never commit real credentials.**
4. Create the database tables the app expects: `Member`, `Staff`, `Login`, `Membership`, `Payment`, `Training_Session`, `Session_Table`, `PaidPlanRegister`, `Complaints`, and related tables. The database schema script is not included in this repository.
5. Press **F5** to run.

## Known limitations

- The database schema script is not included.
- Review password storage and role checks before any production use.

## License

No license specified.
