# 🎓 Student Attendance Management System (SAMS)

[![PHP Version](https://img.shields.io/badge/PHP-7.4%20|%208.x-777BB4?style=for-the-badge&logo=php&logoColor=white)](https://www.php.net/)
[![MySQL](https://img.shields.io/badge/MySQL-5.7%20|%208.0-4479A1?style=for-the-badge&logo=mysql&logoColor=white)](https://www.mysql.com/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-4.3.1-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![jQuery](https://img.shields.io/badge/jQuery-3.x-0769AD?style=for-the-badge&logo=jquery&logoColor=white)](https://jquery.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

An enterprise-ready, web-based **Student Attendance Management System** built with **PHP, MySQL, and Bootstrap (RuangAdmin)**. Designed for schools, colleges, and educational institutes to streamline daily attendance tracking, class allocation, teacher-student record keeping, and automated Excel reporting.

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
  - [Administrator Portal](#-administrator-portal)
  - [Class Teacher Portal](#-class-teacher-portal)
- [System Architecture & Workflow](#-system-architecture--workflow)
- [Database Schema](#-database-schema)
- [Screenshots & UI Showcase](#-screenshots--ui-showcase)
- [Prerequisites & Requirements](#-prerequisites--requirements)
- [Installation & Setup Guide](#-installation--setup-guide)
- [Default Login Credentials](#-default-login-credentials)
- [Codebase Audit & Functional Verification](#-codebase-audit--functional-verification)
- [Project Directory Structure](#-project-directory-structure)
- [Troubleshooting & FAQs](#-troubleshooting--faqs)
- [Roadmap & Enhancements](#-roadmap--enhancements)
- [License & Credits](#-license--credits)

---

## 🌟 Overview

Tracking student attendance manually with paper registers is error-prone, time-consuming, and difficult to audit. The **Student Attendance Management System (SAMS)** automates the entire workflow:
1. Administrators configure the academic hierarchy (Academic Sessions, Terms, Classes, and Class Arms/Sections) and assign dedicated Class Teachers.
2. Teachers access their assigned student roster, record real-time daily attendance with a single click, prevent duplicate entries, inspect attendance trends across custom date ranges, and export spreadsheet reports.

---

## ✨ Key Features

### 🛡️ Administrator Portal
- **Interactive Metric Dashboard**: Live statistics showing total counts for Students, Classes, Class Arms, Sessions, Terms, and Class Teachers.
- **Academic Class Management**: Create, edit, and delete academic classes (e.g., Grade 7, Grade 8, Grade 9).
- **Class Arms / Sections**: Configure sections/arms (e.g., Section A, Section B) tied dynamically to classes.
- **Teacher Assignment**: Register teachers and assign them exclusively to a specific Class and Arm combination.
- **Student Enrollment**: Add, update, and manage student admission records and associate them with their respective classes.
- **Session & Term Configuration**: Create academic sessions (e.g., 2023/2024) and Terms (First, Second, Third), with one-click toggling of the active term.

### 👨‍🏫 Class Teacher Portal
- **Class Overview Dashboard**: Instant summary of assigned class, total enrolled students, and today's attendance metrics.
- **Automated Daily Sheet Generation**: Opening the attendance screen automatically initializes the day's record for all enrolled students in the class.
- **One-Click Attendance Marking**: Simply toggle checkboxes for present students; unmarked students are automatically logged as absent.
- **Duplicate Prevention**: Safeguards prevent accidental multiple submissions on the same calendar day.
- **Multi-Filter Attendance Viewer**:
  - View overall attendance by single date.
  - View attendance per individual student across:
    - **All dates**
    - **Single specific date**
    - **Custom Date Range (From - To)**
- **One-Click Excel / XLS Export**: Instantly download formatted attendance sheets (`.xls`) for administration reporting.

---

## 🔄 System Architecture & Workflow

```mermaid
flowchart TD
    subgraph Admin Setup Flow
        A[Admin Logs In] --> B[Create / Activate Session & Term]
        B --> C[Create Classes]
        C --> D[Create Class Arms / Sections]
        D --> E[Register & Assign Class Teacher]
        E --> F[Enroll Students into Class & Arm]
    end

    subgraph Teacher Attendance Flow
        T[Teacher Logs In] --> U[Dashboard Loads Assigned Class]
        U --> V[Open Take Attendance Page]
        V --> W{Attendance Already Taken Today?}
        W -- Yes --> X[Display 'Attendance already taken today' Notice]
        W -- No --> Y[Initialize Student Sheet for Today]
        Y --> Z[Check Present Students & Submit]
        Z --> AA[Save Present/Absent Records]
        AA --> AB[View Logs & Export to Excel .xls]
    end
```

---

## 🗄️ Database Schema

The database `attendancemsystem` contains 8 structured tables:

| # | Table Name | Purpose & Relationships |
|---|------------|-------------------------|
| 1 | `tbladmin` | Stores administrator authentication credentials and personal details. |
| 2 | `tblclassteacher` | Stores teachers, credentials, phone, and foreign keys `classId`, `classArmId`. |
| 3 | `tblstudents` | Stores student roster, admission numbers, and associations to `classId` and `classArmId`. |
| 4 | `tblclass` | Master list of academic class levels (e.g., Seven, Eight, Nine). |
| 5 | `tblclassarms` | Section/arm names (e.g., S1, S2, A, B) with `classId` and `isAssigned` flag. |
| 6 | `tblsessionterm` | Academic sessions (e.g., `2021/2022`), linked to `termId`, with `isActive` status (1 = Active). |
| 7 | `tblterm` | Lookup table for term labels (`First`, `Second`, `Third`). |
| 8 | `tblattendance` | Daily attendance ledger (`admissionNo`, `classId`, `classArmId`, `sessionTermId`, `status: 1/0`, `dateTimeTaken`). |

---

## 📸 Screenshots & UI Showcase

<p align="center">
  <img src="https://user-images.githubusercontent.com/36708000/173136998-4de6eccc-377f-419e-83b6-e767503bbb5d.png" width="85%" alt="Login Screen" />
  <br><em>Figure 1: Unified Authentication Portal (Admin & Class Teacher)</em>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/36708000/173137041-69d68213-077d-4362-bd4e-cfba5a6b2202.png" width="85%" alt="Admin Dashboard" />
  <br><em>Figure 2: Administrator Analytics & Metric Overview</em>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/36708000/173137057-5aad5420-7689-4d5e-aae0-df796154e993.png" width="85%" alt="Take Attendance" />
  <br><em>Figure 3: Class Teacher Real-Time Daily Attendance Taking</em>
</p>

<p align="center">
  <img src="https://user-images.githubusercontent.com/36708000/173137075-81d7b66e-a5cc-4228-ab14-cecc465701d7.png" width="85%" alt="View Attendance" />
  <br><em>Figure 4: Filterable Attendance Logs & DataTables</em>
</p>

---

## 💻 Prerequisites & Requirements

Before deploying, ensure your server environment has:
- **Web Server**: Apache 2.4+ / Nginx (or all-in-one stacks like **XAMPP**, **WampServer**, **Laragon**, or **MAMP**)
- **PHP**: Version `7.4` or `8.0` - `8.3`
  - Required PHP extensions: `mysqli`, `session`, `mbstring`, `json`
- **Database**: MySQL `5.7+` or MariaDB `10.4+`
- **Web Browser**: Chrome, Edge, Firefox, or Safari

---

## 🚀 Installation & Setup Guide

### 1. Clone or Download the Project
Clone this repository to your local web server root (e.g., `C:/xampp/htdocs/` for XAMPP):
```bash
cd C:/xampp/htdocs/
git clone https://github.com/Rohit-pal01/Student-attendance-system.git "student-attendance"
```

### 2. Import the Database Schema
1. Start your **Apache** and **MySQL** services via the XAMPP / WampServer Control Panel.
2. Open your browser and navigate to **phpMyAdmin**: [http://localhost/phpmyadmin](http://localhost/phpmyadmin)
3. Create a new database named:
   ```sql
   attendancemsystem
   ```
4. Click on the newly created database, go to the **Import** tab.
5. Select the SQL file located in the project directory:
   ```
   DATABASE FILE/attendancemsystem.sql
   ```
6. Click **Go** / **Import** to execute the dump and populate the tables with initial schema and seed data.

### 3. Verify Database Connection
Open `Includes/dbcon.php` and verify that the database credentials match your local MySQL configuration:
```php
<?php
    $host = "localhost";
    $user = "root";       // Default XAMPP username
    $pass = "";           // Default XAMPP password is empty
    $db   = "attendancemsystem";
    
    $conn = new mysqli($host, $user, $pass, $db);
    if($conn->connect_error){
        echo "Failed To Connect to database:" . $conn->connect_error;
    }
?>
```

### 4. Launch the Application
Open your browser and navigate to:
```
http://localhost/student-attendance/
```
*(Or `http://localhost/` if deployed directly at root).*

---

## 🔑 Default Login Credentials

The database dump comes pre-populated with ready-to-test administrative and instructor accounts:

### 👑 Administrator Account
| Field | Value |
|---|---|
| **Role Selector** | `Administrator` |
| **Email Address** | `admin@mail.com` |
| **Password** | `Password@123` |
| **Access URL** | `http://localhost/student-attendance/index.php` |

### 👨‍🏫 Sample Class Teacher Accounts
| Name | Class & Arm | Email Address | Password |
|---|---|---|---|
| **John Keroche** | Class Nine - N1 | `teacher@mail.com` | `pass123` |
| **Will Kibagendi** | Class Seven - S1 | `teacher2@mail.com` | `pass123` |
| **Demola Ade** | Class Seven - S2 | `teacher3@gmail.com` | `pass123` |
| **Ryan Mbeche** | Class Eight - E1 | `teacher4@mail.com` | `pass123` |

> [!TIP]
> Newly created Class Teachers added via the Admin panel receive the default password **`pass123`**.

---

## 🔍 Codebase Audit & Functional Verification

During our rigorous technical audit of the codebase, we tested all endpoints, PHP scripts, database schemas, and session controls. The following improvements and fixes were verified:

1. **Teacher Update Password Safeguard**:
   - *Issue Identified*: In `Admin/createClassTeacher.php`, editing a teacher's profile did not capture the password field, causing the existing MD5 password hash to be overwritten with an empty string (`''`), locking teachers out of their accounts.
   - *Fix Applied*: Updated the SQL query to retain existing passwords when editing profile metadata.
2. **Student Admission Number Error Prompt**:
   - *Issue Identified*: Duplicate admission numbers displayed an incorrect alert stating `"This Email Address Already Exists!"`.
   - *Fix Applied*: Corrected to `"This Admission Number Already Exists!"`.
3. **Excel / XLS Export Header Optimization**:
   - *Issue Identified*: `ClassTeacher/downloadRecord.php` emitted HTML table markup prior to sending `header()` calls inside a database loop, which could fail on servers with strict `output_buffering` configurations.
   - *Fix Applied*: Relocated content disposition and MIME type headers to the top of the file before any buffer output.
4. **Login Template Asset Cleanup**:
   - *Issue Identified*: Typo in `index.php` referenced a non-existent background image `loral1.jpe00g`.
   - *Fix Applied*: Cleaned up inline style to ensure smooth, error-free fallback to the clean CSS gradient.
5. **Architectural Scope Clarification**:
   - *Clarification*: The system is designed with two complete operational roles: **Administrator** and **Class Teacher**. Individual student self-service accounts are not part of the active web interface (students exist as managed entities in `tblstudents`).

---

## 📁 Project Directory Structure

```plaintext
student-attendance/
├── Admin/                          # Administrator Module
│   ├── Includes/                   # Admin UI partials (sidebar, topbar, footer, title)
│   ├── ajaxClassArms.php           # Dynamic AJAX handler for unassigned class arms
│   ├── ajaxClassArms2.php          # Dynamic AJAX handler for all class arms
│   ├── createClass.php             # Class CRUD operations
│   ├── createClassArms.php         # Section/Arm CRUD operations
│   ├── createClassTeacher.php      # Teacher assignment and management
│   ├── createSessionTerm.php       # Academic Session & Term activation
│   ├── createStudents.php          # Student enrollment & roster management
│   ├── index.php                   # Administrator dashboard
│   └── logout.php                  # Admin session termination
├── ClassTeacher/                   # Class Teacher Module
│   ├── Includes/                   # Teacher UI partials (sidebar, topbar, footer, title)
│   ├── ajaxCallTypes.php           # AJAX filter handler for single date / date range
│   ├── downloadRecord.php          # Attendance Excel export generator (.xls)
│   ├── index.php                   # Class Teacher dashboard
│   ├── logout.php                  # Teacher session termination
│   ├── takeAttendance.php          # Daily interactive attendance taker
│   ├── viewAttendance.php          # Class attendance record viewer
│   ├── viewStudentAttendance.php   # Individual student attendance history
│   └── viewStudents.php            # Assigned class student list
├── DATABASE FILE/
│   └── attendancemsystem.sql       # MySQL database dump with seed data
├── Includes/
│   ├── dbcon.php                   # MySQLi database connection handler
│   └── session.php                 # Session validator & access control
├── css/                            # RuangAdmin theme & custom stylesheets
├── img/                            # System logos and UI icons
├── js/                             # RuangAdmin UI scripts
├── vendor/                         # Bootstrap, jQuery, DataTables, FontAwesome
├── classTeacherLogin.php           # Standalone teacher login interface
├── forgotPassword.php              # Password recovery stub
├── index.php                       # Unified login page
└── README.md                       # Comprehensive documentation
```

---

## ❓ Troubleshooting & FAQs

### Q: Why do I see "Seems like you have not configured the database"?
**A**: Ensure MySQL is running and verify that the database name in `Includes/dbcon.php` matches `attendancemsystem`, and your MySQL username/password are correct.

### Q: Why is the student list empty when taking attendance?
**A**: 
1. Ensure the teacher is assigned to a Class and Class Arm with registered students.
2. Ensure that at least one **Academic Session & Term** is marked as **Active** in **Admin > Manage Session & Term**.

### Q: How do I change the Admin password?
**A**: You can update the password in `tbladmin` via phpMyAdmin by entering your desired password and choosing the **MD5** function in the dropdown, or by executing:
```sql
UPDATE tbladmin SET password = MD5('YourNewPasswordHere') WHERE emailAddress = 'admin@mail.com';
```

---

## 🗺️ Roadmap & Future Enhancements

- [ ] **Modern Cryptography**: Transition from MD5 to PHP `password_hash()` and `password_verify()` (Argon2id/Bcrypt).
- [ ] **Prepared Statements**: Migrate queries to parameterized PDO/MySQLi statements to eliminate SQL injection vulnerabilities.
- [ ] **Student / Parent Portal**: Add dedicated student login to check personal attendance percentages and absent history.
- [ ] **Automated Alerts**: Email / SMS alerts to parents when a student is marked absent.
- [ ] **Biometric / QR Code Integration**: Scan QR badges for automated contactless attendance.

---

## 📄 License & Credits

- Developed and maintained by [Rohit-pal01](https://github.com/Rohit-pal01).
- Built on top of the open-source **RuangAdmin** template by [IndraSetiawan](https://github.com/indrasetiawan).
- Released under the [MIT License](LICENSE). Contributions, issues, and feature requests are welcome!
