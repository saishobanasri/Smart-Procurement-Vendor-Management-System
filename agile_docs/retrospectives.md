# Sprint Retrospectives — Smart Procurement & Vendor Management System

**Project:** Smart Procurement & Vendor Management System  
**Internship:** Infosys Springboard Virtual Internship, 2026

---

## Sprint 1 Retrospective — Environment Setup & Core Design

**What went well:**
- Spring Boot project initialized quickly with the required dependencies (JPA, Hibernate, JDBC, MySQL)
- MySQL schema designed cleanly with well-defined entity relationships
- Vite + React frontend setup was fast and worked smoothly

**What could be improved:**
- Took time troubleshooting MySQL connection issues in `application.properties`
- Should have set up Postman collections earlier in the sprint

**Action Items:**
- Document database config steps for reference in later sprints
- Set up Postman collection at the start of each sprint

---

## Sprint 2 Retrospective — Vendor & Workflow Modules

**What went well:**
- REST APIs for vendor registration and requisition submission were completed on time
- Multi-level approval workflow logic worked as expected
- Frontend vendor registration form connected to the backend API successfully

**What could be improved:**
- Role-based access took longer than estimated — Spring Security configuration was complex
- Some API response formats were inconsistent between modules

**Action Items:**
- Standardize API response format (use a common ApiResponse wrapper class)
- Allocate extra time for security configurations in future sprints

---

## Sprint 3 Retrospective — PO Tracking & Analytics

**What went well:**
- JasperReports integration was completed successfully — PDF export worked on first try
- PO lifecycle tracking APIs were clean and easy to test in Postman
- Frontend PO tracker page displayed real-time status updates correctly

**What could be improved:**
- Excel export using JasperReports required additional configuration that was not in the initial plan
- Vendor performance report query was slow — needed JDBC optimization for large datasets

**Action Items:**
- Use JDBC for all report-fetching queries (already planned for Sprint 4 review)
- Test export functionality across different environments before final sprint

---

## Sprint 4 Retrospective — Security, Testing & Deployment

**What went well:**
- Global exception handling via `@ControllerAdvice` worked cleanly across all modules
- Audit logging captured all create/update/delete events correctly
- GitHub repository set up with proper folder structure, README, and MIT license

**What could be improved:**
- Frontend login and role-based routing took more time than expected
- Could have written more integration tests throughout earlier sprints rather than leaving all testing to the final sprint

**Action Items (Future Projects):**
- Write unit tests alongside feature development in every sprint
- Plan frontend authentication earlier in the project timeline

---

## Overall Project Retrospective

**Key Achievements:**
- Successfully built a full-stack procurement system from scratch in 8 weeks
- All 5 modules (Vendor, Procurement, PO Tracking, Analytics, Security) implemented and functional
- REST APIs tested and verified via Postman
- JasperReports integrated for PDF/Excel export
- GitHub repository published with complete documentation

**Key Learnings:**
- Spring Boot + Hibernate accelerates backend development significantly
- Postman is essential for API-first development — test early and often
- Breaking features into small user stories makes progress measurable
- Role-based access control should be designed from day one, not added at the end

**What I Would Do Differently:**
- Write unit tests (JUnit) from Sprint 1 onward
- Set up CI/CD pipeline for automatic testing on each push
- Add Swagger/OpenAPI documentation for all REST endpoints
