# 🏥 Employee Leave Management System (ELMS)
### A Web-Based Staff Leave & Attendance Management System for Klinik Pergigian Dr. Mohammad Rembau

## 📋 Overview
**Employee Leave Management System (ELMS)** is a web-based enterprise application developed for **Klinik Pergigian Dr. Mohammad Rembau** to modernize and streamline staff leave management. The system bridges the administrative workflow between clinic employees and management by replacing manual paper-based leave forms with a centralized, automated digital platform.

This project serves two primary user groups within a unified web portal:
- 👩‍⚕️ **Employee Portal** – Enables clinic staff to check real-time leave balances, submit leave applications, upload supporting documents, and track request statuses.
- 👨‍💼 **Administrator Dashboard** – Allows clinic management to review incoming requests, verify eligibility, approve or reject applications, and monitor staff attendance records.

Together, these modules provide a complete end-to-end solution for reducing administrative errors and enforcing statutory leave compliance under Malaysia's **Employment Act 1955 (Act 265)**.

## ✨ System Architecture
The **Employee Leave Management System** is built using a **Model-View-Controller (MVC)** web architecture that connects dynamic Java Server Pages with a relational Oracle backend:
- 💻 **Frontend (View):** HTML5, CSS3, JavaScript, JSP (JavaServer Pages)
- ⚙️ **Backend (Controller & Model):** Java Servlets, JavaBeans, JDBC
- 🗄️ **Database:** Oracle Database (DBMS)
- 🌐 **Web Server:** Apache Tomcat

## 🚀 Key Features

### 👩‍⚕️ Employee Portal
- Secure Staff Login & Session Authentication
- Real-Time Leave Balance Dashboard (Annual, Medical, Emergency, Unpaid)
- Online Leave Application Submission
- Supporting Document Upload (e.g., Medical Certificates / MC)
- Automated Working-Day Calculation (Excludes Public Holidays)
- Leave Application Status Tracking (Pending, Approved, Rejected)
- Personal Leave History & Profile Management

### 👨‍💼 Administrator Dashboard
- Administrator Login & Role-Based Access Control
- Clinic-Wide Leave & Attendance Overview
- Automated Employment Act 1955 (Act 265) Entitlement Calculation
- Review Leave Request Details & Supporting Attachments
- One-Click Approve / Reject Workflow with Remarks
- Employee Profile & Tenure Management
- Public Holiday Schedule Configuration
- Historical Leave & Attendance Reporting

## 🛠 Technology Stack

| Layer | Technologies |
| :--- | :--- |
| 💻 **Frontend** | HTML5, CSS3, JavaScript, JSP |
| ⚙️ **Backend** | Java Servlets, JavaBeans, JDBC |
| 🗄️ **Database** | Oracle Database (DBMS) |
| 🌐 **Server & IDE** | Apache Tomcat, Eclipse IDE, Git |

## 📂 Project Structure
```text
Employee-Leave-Management-System/
├── src/
│   └── main/
│       ├── java/               # Java Servlets, Models (JavaBeans) & DAO Classes
│       └── webapp/             # JSP Pages, CSS, JS, Images & WEB-INF
├── .gitignore
└── README.md
```

##🚀 Getting Started
⚙️ Prerequisites
Install Java Development Kit (JDK 8 or higher) and Eclipse IDE for Enterprise Java and Web Developers.

Install Apache Tomcat (v9.0+) and Oracle Database (XE / Standard Edition).

##💻 Web Application Setup
Clone this repository and import the project into Eclipse IDE (File > Import > Existing Projects into Workspace).

Configure your Oracle Database tables and update the JDBC connection credentials (URL, Username, Password) in the database connection utility class.

Ensure the ojdbc driver library is configured in the project's Build Path / WEB-INF/lib.

Right-click the project and select Run As > Run on Server using Apache Tomcat.

Launch http://localhost:8080/LeaveManagementSystem/ in your web browser.
