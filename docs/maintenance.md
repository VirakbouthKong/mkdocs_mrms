# 9. Maintenance and Support

!!! info "Draft: not confirmed yet"
    The system is still being built and is not live yet. The maintenance plan, the support contact and the Phase 2 roadmap are proposals, still to be confirmed with LY Rithy.

| Area | Activity | Frequency |
| --- | --- | --- |
| Backup | Back up the database and the four file folders (room photos, profile photos, signatures, booking files); test a restore | Daily backup; monthly restore test |
| Monitoring | Check the API health page (`/api/v1/health`), disk space for the file folders, and the error logs. The log shows a line from the expiry job every minute. | Weekly |
| Security | Apply operating system, Python, MySQL and web server security updates | Monthly, or when released |
| Updates | Update the Python and dashboard packages; run all automated tests before releasing | Every 3 months |
| Master data | Add the next year's public holidays; keep rooms, owners, heads, Protocol and IT Staff up to date when people move, and give every new user a division | Yearly for holidays; when staff change |
| Issue handling | Users report bugs to BSG; each is logged, given a priority and fixed | As reported |
| Change requests | New features are reviewed and approved by LY Rithy before work starts | As requested |

Bookings and their files are kept; nothing is deleted automatically. Watch the disk space used by booking files as the years go by.

## 9.1 Phase 2 Roadmap

These features are not in version 1 ([section 2.8](analysis.md#28-phase-1-and-phase-2-features)). They can be added once Phase 1 is stable in production:

- Attendance report: who attended each meeting
- Reports, charts and an audit log
- A backup approver among room owners
- Site closures and room repair dates
- A door pass linked to a real door lock

## 9.2 Handover

Everything the next developer needs is in the project:

| What | Where |
| --- | --- |
| Source code | `meeting_room_api` (API) and `meeting_room_api/admin_dashboard` (dashboard), in Git |
| Requirements | `docs/superpowers/specs/2026-11-26-room-booking-api-requirements-v3.md` (the current version) |
| Design notes | The other files in `docs/superpowers/specs/` |
| How to run it | `run.bat` starts MySQL, applies migrations, adds the roles and first Admin, and starts the API. `npm run dev` starts the dashboard. |
| Tests | `pytest` for the API; `npm run test:unit` and `npm run test:e2e` for the dashboard ([section 6.2](testing.md#62-automated-tests)) |
| This documentation | `mkdocs-MRMS`; run `mkdocs serve` to view it |
