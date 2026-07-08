<div align="center">

# 🚀 Elevix EMS

### Open Source Employee Management System for Modern Businesses

<p>
A powerful, modular, and scalable Employee Management System built with Laravel to help businesses manage employees, teams, projects, resources, communication, and daily operations from a single platform.
</p>

<p>

![Laravel](https://img.shields.io/badge/Laravel-12-FF2D20?style=for-the-badge\&logo=laravel\&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-8.4-777BB4?style=for-the-badge\&logo=php\&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge\&logo=react\&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-Ready-3178C6?style=for-the-badge\&logo=typescript\&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

</p>

<p>

⭐ Star this repository if you find it useful!

</p>

</div>

---

# 📖 Overview

Managing a growing business shouldn't require multiple disconnected tools.

**Elevix EMS** is designed as an all-in-one platform for organizations to manage their workforce, projects, resources, communication, attendance, and operations efficiently.

The project is completely open source and community-driven, while an enterprise SaaS edition with advanced capabilities will be developed separately.

---

# ✨ Core Features

| Module                      | Status |
| --------------------------- | ------ |
| 🔐 Authentication           | 🚧     |
| 👥 Employee Management      | 🚧     |
| 🏢 Organizations            | 🚧     |
| 👨‍💼 Teams & Departments   | 🚧     |
| 🛡 Role & Permission System | 🚧     |
| 📁 Resource Management      | 🚧     |
| 💬 Internal Chat            | 🚧     |
| 📢 Announcements            | 🚧     |
| 📅 Attendance               | 🚧     |
| 📝 Leave Management         | 🚧     |
| 📊 Reports & Analytics      | 🚧     |
| 📚 Knowledge Base           | 🚧     |
| 📂 File Manager             | 🚧     |
| 📋 Project Management       | 🚧     |
| 🤖 AI Assistant             | 🔮     |
| ☁️ Multi-Tenant SaaS        | 🔮     |

---

# 🖼 Planned Dashboard

```text
┌─────────────────────────────────────────────────────────────┐
│ Dashboard                                                   │
├─────────────────────────────────────────────────────────────┤
│ Employees │ Projects │ Attendance │ Resources │ Analytics   │
├─────────────────────────────────────────────────────────────┤
│ Active Employees        124                            ▲12% │
│ Ongoing Projects         18                             ▲4% │
│ Attendance Today        97%                             ▲2% │
│ Pending Tasks           41                              ▼3% │
├─────────────────────────────────────────────────────────────┤
│ Team Activity │ Notifications │ Recent Uploads │ Calendar │
└─────────────────────────────────────────────────────────────┘
```

---

# 🏗 Architecture

```text
Organizations
      │
      ├── Departments
      │
      ├── Teams
      │      │
      │      ├── Managers
      │      └── Employees
      │
      ├── Projects
      ├── Resources
      ├── Attendance
      ├── Chat
      ├── Knowledge Base
      └── Reports
```

---

# 🛠 Technology Stack

### Backend

* Laravel
* PHP
* PostgreSQL
* Redis
* Laravel Reverb
* Laravel Horizon
* Laravel Sanctum

### Frontend

* React
* TypeScript
* Tailwind CSS
* Inertia.js
* shadcn/ui

### Infrastructure

* Docker
* Nginx
* GitHub Actions
* MinIO (S3 Compatible Storage)

---

# 📂 Project Structure

```text
app/
│
├── Domains/
│   ├── Authentication/
│   ├── Organizations/
│   ├── Employees/
│   ├── Teams/
│   ├── Projects/
│   ├── Resources/
│   ├── Chat/
│   ├── Attendance/
│   ├── Reports/
│   └── AI/
│
├── Actions/
├── Events/
├── Jobs/
├── Policies/
├── Services/
└── Notifications/
```

---

# 🛣 Roadmap

## Phase 1

* Authentication
* Organizations
* Employee Management
* Teams
* Roles & Permissions
* Resource Center

## Phase 2

* Projects
* Tasks
* Attendance
* Leave Management
* Internal Chat
* Notifications

## Phase 3

* Analytics
* Knowledge Base
* Reports
* Mobile API
* AI Assistant

## Phase 4

* Multi-Tenant SaaS
* Billing
* White Label
* Enterprise Features
* Marketplace

---

# 🤝 Contributing

Contributions are welcome!

You can help by:

* Reporting bugs
* Improving documentation
* Suggesting new features
* Submitting pull requests
* Reviewing code

Please create an issue before starting major work so we can discuss the implementation.

---

# 💡 Vision

Our goal is to build the most developer-friendly and extensible open-source Employee Management System.

Instead of focusing only on HR, Elevix EMS aims to become a complete operating platform for companies by combining employee management, collaboration, project management, documentation, communication, and business operations in one modern application.

---

# 📄 License

Distributed under the **MIT License**.

See the `LICENSE` file for details.

---

<div align="center">

## Built with ❤️ by Elevix Digital

**Building modern software for modern businesses.**

If this project helps you, consider giving it a ⭐ on GitHub.

</div>
