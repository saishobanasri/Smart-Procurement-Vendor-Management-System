# Sprint Plans — Smart Procurement & Vendor Management System

**Project:** Smart Procurement & Vendor Management System  
**Duration:** 8 Weeks (4 Sprints × 2 Weeks)  
**Methodology:** Agile Scrum

---

## Sprint 1 — Environment Setup & Core Design (Weeks 1–2)

**Sprint Goal:** Configure development environment, set up project structure, define database schema, and build core data models.

**Sprint Backlog:**

| Task | Description | Status |
|------|-------------|--------|
| Environment Setup | Install Java, Spring Boot, MySQL, React (Vite), Node.js | Done |
| Spring Boot Project Init | Initialize Spring Boot project with Hibernate, JPA, JDBC dependencies | Done |
| MySQL Database Schema | Create `smart_procurement` database; define entity tables | Done |
| Vendor Data Model | Design Vendor entity (id, name, contact, rating, compliance status) | Done |
| PO Data Model | Design PurchaseOrder entity (id, status, amount, vendor, created_by) | Done |
| Requisition Data Model | Design Requisition entity (id, requested_by, items, status) | Done |
| REST API Skeleton | Create base Controller, Service, Repository layers for each module | Done |
| Frontend Project Init | Initialize React + Vite frontend; set up folder structure | Done |
| Postman Setup | Configure Postman collection for API testing | Done |

**Definition of Done:** Spring Boot app starts on port 8097; MySQL schema created; React app starts on port 5173.

---

## Sprint 2 — Vendor & Procurement Workflow Modules (Weeks 3–4)

**Sprint Goal:** Implement the Vendor Management Hub and Procurement Workflow Automation Engine with fully functional REST APIs.

**Sprint Backlog:**

| Task | User Story | Status |
|------|-----------|--------|
| Vendor Registration API | US-01: POST /vendors — register new vendor | Done |
| Vendor Profile API | US-02: GET /vendors/{id}, PUT /vendors/{id} — view and edit | Done |
| Vendor Compliance Check | US-03: Compliance status field + validation logic | Done |
| Vendor Rating System | US-04: POST /vendors/{id}/ratings — add performance rating | Done |
| Requisition Submission API | US-06: POST /requisitions — submit procurement request | Done |
| Approval Workflow API | US-07, US-08: POST /requisitions/{id}/approve or /reject — multi-level | Done |
| Auto PO Generation | US-09: PO auto-created when requisition reaches final approved state | Done |
| Role-Based Access Setup | US-05, US-17: Define roles; restrict endpoints by role | Done |
| Frontend — Vendor Pages | Vendor list, vendor registration form, vendor detail view | Done |
| Frontend — Requisition Pages | Requisition form, approval dashboard | Done |

**Definition of Done:** All vendor and requisition APIs return correct responses in Postman; frontend pages load and call backend APIs successfully.

---

## Sprint 3 — PO Tracking & Analytics (Weeks 5–6)

**Sprint Goal:** Implement real-time Purchase Order tracking and JasperReports-based analytics with PDF/Excel export.

**Sprint Backlog:**

| Task | User Story | Status |
|------|-----------|--------|
| PO Tracking API | US-10: GET /purchase-orders — real-time PO status list | Done |
| PO Status Update API | US-13: PUT /purchase-orders/{id}/status — update lifecycle stage | Done |
| Vendor PO View API | US-11: GET /purchase-orders?vendorId={id} — POs for a vendor | Done |
| PO History/Audit API | US-12: GET /purchase-orders/{id}/history — full lifecycle log | Done |
| JasperReports Integration | Integrate JasperReports library; design .jrxml templates | Done |
| Cost Optimization Report | US-14: GET /reports/cost-optimization — generate spend analysis | Done |
| PDF/Excel Export | US-15: Export report as PDF and Excel | Done |
| Vendor Performance Report | US-16: GET /reports/vendor-performance — performance analytics | Done |
| Frontend — PO Tracker | PO list view with real-time status, filter by status/vendor | Done |
| Frontend — Reports Page | Reports dashboard with download buttons | Done |

**Definition of Done:** PO lifecycle tracking works end-to-end; JasperReports generates downloadable PDF reports; all APIs verified in Postman.

---

## Sprint 4 — Security, Testing & Deployment (Weeks 7–8)

**Sprint Goal:** Finalize role-based access control, add exception handling, complete audit logging, and deploy the full-stack system.

**Sprint Backlog:**

| Task | User Story | Status |
|------|-----------|--------|
| Exception Handling | US-18: Global exception handler using @ControllerAdvice | Done |
| Audit Logging | US-19: Log critical actions (create/update/delete) to audit_log table | Done |
| Role Access Enforcement | US-17: Spring Security / manual role check on all endpoints | Done |
| Integration Testing | Test full workflows (register vendor → create requisition → approve → PO) | Done |
| API Testing (Postman) | Verify all endpoints; document in Postman collection | Done |
| Frontend — Login/Auth | Login page with role-based routing | Done |
| Frontend — Final UI Polish | Responsive layout, error messages, loading states | Done |
| GitHub Repository Setup | Push Backend + Frontend + Agile Docs + README + LICENSE to GitHub | Done |
| Documentation | Complete README.md with setup instructions | Done |

**Definition of Done:** System runs end-to-end with all roles; exception handling catches errors gracefully; audit logs written; GitHub repository published.

---

## Velocity Summary

| Sprint | Planned Story Points | Completed |
|--------|---------------------|-----------|
| Sprint 1 | 18 | 18 |
| Sprint 2 | 24 | 24 |
| Sprint 3 | 26 | 26 |
| Sprint 4 | 19 | 19 |
| **Total** | **87** | **87** |
