# 4. Implementation

## 4.1 Technology Stack

| Layer | Technology |
| --- | --- |
| Frontend | [e.g. HTML/CSS/JavaScript, React or Vue — to confirm] |
| Backend | [e.g. Laravel, ASP.NET, Node.js or Spring Boot — to confirm] |
| Database | [e.g. MySQL, SQL Server or PostgreSQL — to confirm] |
| Web server / OS | [e.g. Nginx or IIS on Ubuntu / Windows Server — to confirm] |
| Version control | Git |
| Documentation | MkDocs (this site) |

## 4.2 Modules

| Module | What it does | Phase |
| --- | --- | --- |
| Authentication | Login, logout, session, password hashing, roles | 1 |
| Room management | CRUD for rooms, enable / disable | 1 |
| Booking | Create, edit, cancel, conflict check (BR-01) | 1 |
| Calendar | Day / week view of all rooms | 1 |
| Notification | Confirmation email; reminders in Phase 2 | 1 / 2 |
| Reporting | Usage by room, department and period; export to Excel | 2 |
| Approval | Pending → Approved / Rejected for restricted rooms | 2 |
| Audit log | Records every booking change | 1 |

## 4.3 Development Standards

- Validate all input on the server, not only in the browser.
- Use parameterised queries to prevent SQL injection.
- Run the conflict check inside a database transaction so two users cannot book the same slot at once.
- Store times in one time zone (Asia/Phnom_Penh, UTC+7).
- Commit to Git with clear messages; one branch per feature.

## 4.4 Environments

| Environment | Purpose |
| --- | --- |
| Development | Developer's local machine |
| Test (UAT) | Department test server, for testing and user acceptance |
| Production | Live server for all staff, after approval |
