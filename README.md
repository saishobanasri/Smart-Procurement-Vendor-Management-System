# Smart Procurement & Vendor Management System

> Full-Stack Enterprise Procurement Platform  
> Infosys Springboard Virtual Internship — 2026

---

## Overview

A procurement and vendor management platform that streamlines vendor onboarding, automates procurement workflows, tracks purchase orders, and generates cost optimization reports.

**Tech Stack:** Java · Spring Boot · Hibernate · MySQL · React · REST APIs · JasperReports

---

## Features

- Centralized vendor profile management with role-based access
- Automated procurement workflows for requisitions and approvals
- Real-time purchase order (PO) tracking and lifecycle monitoring
- JasperReports-based analytics for cost optimization (PDF/Excel exports)
- Role-based access for Employees, Managers, Admins, and Vendors
- Exception handling and audit logging

---

## Project Structure

```
SmartProcurementVendorManagementSystem/
├── Backend/               # Spring Boot (Java) REST API
│   ├── src/
│   │   └── main/
│   │       ├── java/      # Controllers, Services, Repositories, Models
│   │       └── resources/ # application.properties, JasperReports templates
│   └── pom.xml
├── Frontend/              # React (Vite) Web Application
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── App.jsx
│   └── package.json
├── agile-docs/            # Agile documentation
│   ├── product-backlog.md
│   ├── sprint-plans.md
│   └── retrospectives.md
├── LICENSE                # MIT License
└── README.md
```

---

## Modules

| Module | Description |
|--------|-------------|
| Vendor Management Hub | Vendor registration, profiles, compliance checks, ratings |
| Procurement Workflow Engine | Requisition requests, approvals, PO creation |
| Purchase Order Tracking | PO lifecycle from request to fulfillment |
| Analytics & Reporting | Cost optimization, spend analysis via JasperReports |
| Role-Based Access & Security | Access control, exception handling, audit logging |

---

## Getting Started

### Backend (Spring Boot)

```bash
cd Backend
# Configure database in src/main/resources/application.properties
# Set spring.datasource.url, username, password for MySQL
mvn spring-boot:run
# Runs on http://localhost:8097
```

### Frontend (React + Vite)

```bash
cd Frontend
npm install
npm run dev
# Runs on http://localhost:5173
```

### Database

```sql
CREATE DATABASE smart_procurement;
-- Hibernate auto-DDL will create all tables on first run
```

---

## API Endpoints (Sample)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/vendors` | Get all vendors |
| POST | `/vendors` | Register new vendor |
| GET | `/purchase-orders` | Get all POs |
| POST | `/purchase-orders` | Create new PO |
| GET | `/reports/cost-optimization` | Generate cost report |

---

## License

This project is licensed under the [MIT License](LICENSE).

---

## Author

**Sai Shobana Sri**  
Infosys Springboard Virtual Internship, 2026
