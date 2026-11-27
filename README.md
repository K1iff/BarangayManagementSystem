# Barangay Management System

A web-based Barangay Information and Document Management System (`BarangayLangkiwaSystem`) built with ASP.NET Core MVC and C#, designed to streamline resident profiling, automated DOCX certificate generation, public resident portal requests, and administrative reporting for Barangay Langkiwa.

![Platform](https://img.shields.io/badge/Platform-Web-0078D4?style=flat-square&logo=microsoft&logoColor=white)
![Language](https://img.shields.io/badge/Language-C%23-512BD4?style=flat-square&logo=csharp&logoColor=white)
![Framework](https://img.shields.io/badge/Framework-ASP.NET_Core_MVC-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![UI](https://img.shields.io/badge/UI-Bootstrap_5_%26_Razor-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Status](https://img.shields.io/badge/Status-Shipped-10B981?style=flat-square)

---

## Features

* **Resident Profiling & Management:** Full CRUD operations (`ResidentsController`) for registering, updating, viewing, and managing resident records organized by Purok.
* **Automated DOCX Certificate Generation:** Dynamically populates `.docx` templates (`Barangay Clearance`, `Certificate of Indigency`, `Certificate of Residency`) stored in `wwwroot/templates/` and outputs ready-to-download documents to `wwwroot/generated/`.
* **Public Resident Portal:** Self-service request workflow (`PortalController`) allowing residents to submit certificate requests online and receive confirmation tracking.
* **Administrative Reporting & Logs:** Generates Purok demographic breakdowns, certificate issuance reports, and system activity audit logs (`ReportsController`).
* **Role-Based Account & User Management:** Secure login authentication (`AccountsController`), access control (`AccessDenied`), and staff profile administration (`UserManagementController`).

---

## How it Works

1. **Authentication & Dashboard:** Authorized barangay staff sign in via `Accounts/Login` and view summary analytics (`DashboardViewModel`) on `Home/Index`.
2. **Resident Registry:** Staff register new residents or update existing records through `ResidentsController`, stored and managed via `InMemoryDataStore.cs`.
3. **Certificate Requests & Issuance:** Residents submit requests through `Portal/Index` (or staff initiate issuance directly in `Certificates/Create`), after which `CertificatesController` merges resident data into the corresponding `.docx` template and logs the transaction.
4. **Reports & Audit Tracking:** Administrators generate and review issuance summaries and system activity logs under `ReportsController`.

---

## Tech Stack

* **Backend:** C#, ASP.NET Core MVC (`BarangayLangkiwaSystem.csproj`)
* **Frontend:** Razor Views (`.cshtml`), HTML5, CSS3, Bootstrap 5, jQuery & Unobtrusive Validation
* **Document Engine:** `.docx` template merging (`wwwroot/templates/` to `wwwroot/generated/`)
* **Data Layer:** In-memory repository (`Data/InMemoryDataStore.cs`)

---

## Project Structure

```text
BarangayManagementSystem/
├── BarangayLangkiwaSystem.slnx
├── Requirements.md
└── BarangayLangkiwaSystem/
    ├── BarangayLangkiwaSystem.csproj
    ├── BarangayLangkiwaSystem.sln
    ├── Program.cs
    ├── appsettings.json
    ├── Controllers/
    │   ├── AccountsController.cs
    │   ├── BaseController.cs
    │   ├── CertificatesController.cs
    │   ├── HomeController.cs
    │   ├── PortalController.cs
    │   ├── ReportsController.cs
    │   ├── ResidentsController.cs
    │   └── UserManagementController.cs
    ├── Data/
    │   └── InMemoryDataStore.cs
    ├── Models/
    │   ├── CertificateRequest.cs
    │   ├── CertificationLog.cs
    │   ├── CertificationType.cs
    │   ├── DashboardViewModel.cs
    │   ├── Login.cs
    │   ├── PurokReportViewModel.cs
    │   ├── ReportLog.cs
    │   ├── Resident.cs
    │   ├── SystemActivity.cs
    │   └── UserAccounts.cs
    ├── ViewModels/
    │   ├── AllData.cs
    │   ├── CertificateIssueVM.cs
    │   └── CertificateLogVM.cs
    ├── Views/
    │   ├── Accounts/
    │   ├── Certificates/
    │   ├── Home/
    │   ├── Portal/
    │   ├── Reports/
    │   ├── Residents/
    │   ├── Shared/
    │   └── UserManagement/
    └── wwwroot/
        ├── css/
        ├── generated/          # Output directory for generated .docx certificates
        ├── images/             # Municipal and barangay seals/assets
        ├── js/
        ├── lib/                # Bootstrap and jQuery libraries
        └── templates/          # Master .docx certificate templates
```

---

## Getting Started

### Prerequisites

* **.NET SDK:** .NET 8.0 SDK or newer
* **IDE:** Visual Studio 2022, Visual Studio Code (with C# Dev Kit), or JetBrains Rider

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/k1iff/BarangayManagementSystem.git](https://github.com/k1iff/BarangayManagementSystem.git)
   cd BarangayManagementSystem/BarangayLangkiwaSystem
   ```

2. **Restore dependencies:**
   ```bash
   dotnet restore
   ```

3. **Run the application:**
   ```bash
   dotnet run
   ```
   Alternatively, open `BarangayLangkiwaSystem.sln` in Visual Studio and press `F5` to launch via IIS Express or Kestrel.

4. **Access in Browser:**
   * Open the local URL shown in your terminal (typically `https://localhost:7xxx` or `http://localhost:5xxx`).

---

## Usage Examples

* **Submitting a Public Request:** Navigate to `/Portal` to submit a certificate request as a resident and view the confirmation receipt on `/Portal/Confirmation`.
* **Issuing a Barangay Certificate:** Log in as staff, go to **Certificates > Create**, select a resident and certification type (`Barangay Clearance`, `Certificate of Indigency`, or `Certificate of Residency`), and generate a formatted `.docx` file.
* **Generating Purok & Issuance Reports:** Open **Reports > Generate** to filter certificate logs and system activity by Purok or date range.

---

## How to Contribute

1. **Fork the repository** on GitHub.
2. **Create a feature branch** from `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
3. **Commit your changes** with clear, descriptive messages:
   ```bash
   git commit -m "Add EF Core SQL Server persistence provider"
   ```
4. **Push to your branch** and open a **Pull Request** detailing your updates.

---

## Important Links

* **Repository:** [github.com/k1iff/BarangayManagementSystem](https://github.com/k1iff/BarangayManagementSystem)
* **System Requirements:** `Requirements.md` (included in repository root)
* **Issues & Bug Reports:** [github.com/k1iff/BarangayManagementSystem/issues](https://github.com/k1iff/BarangayManagementSystem/issues)

---

Made by [k1iff](https://github.com/k1iff)
