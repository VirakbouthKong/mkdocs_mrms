# 2. System Analysis

## 2.1 Current Process (As-Is)

1. A staff member asks around, or checks a shared sheet, to find a free room.
2. They reserve it by message or by writing their name in the sheet.
3. No one checks for conflicts, so two teams can arrive for the same room.
4. Cancelled meetings are rarely removed, so rooms look busy when they are free.

## 2.2 Problems Identified

| # | Problem | Impact |
| --- | --- | --- |
| P1 | Double bookings | Meetings delayed or moved at the last minute |
| P2 | No real-time availability | Time wasted finding a free room |
| P3 | Unused reservations | Rooms blocked but empty |
| P4 | No history or reports | Management cannot see room usage |
| P5 | No access control | Anyone can change or delete others' bookings |

## 2.3 Proposed Solution (To-Be)

A web application where staff log in, view a calendar of all rooms, and book a free slot. The system blocks overlapping bookings, sends confirmations and reminders, and lets admins manage rooms and view usage reports.

## 2.4 Requirements

### Functional requirements

| ID | Requirement |
| --- | --- |
| FR-01 | Users log in with their staff account |
| FR-02 | Users view rooms with capacity, location and facilities |
| FR-03 | Users view availability by day and week in a calendar |
| FR-04 | Users create a booking: room, date, start/end time, title, attendees |
| FR-05 | The system rejects a booking that overlaps an existing one |
| FR-06 | Users edit or cancel their own bookings |
| FR-07 | Users receive email confirmation and reminders |
| FR-08 | Admins add, edit and disable rooms |
| FR-09 | Admins manage users and roles |
| FR-10 | Admins view and export booking reports |
| FR-11 | Recurring bookings (daily / weekly) |
| FR-12 | Approval workflow for restricted rooms |

### Non-functional requirements

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Security | Password hashing, role-based access, HTTPS, session timeout |
| NFR-02 | Performance | Pages load in under 3 seconds on the internal network |
| NFR-03 | Availability | Available during working hours; daily backup |
| NFR-04 | Usability | Booking completed in 3 steps or fewer; works on desktop and phone browsers |
| NFR-05 | Auditability | Every create, edit and cancel is logged with user and time |
| NFR-06 | Compliance | Follows the institution's IT security policy |

## 2.5 Phase 1 and Phase 2 Features

| Feature | Phase | Requirement |
| --- | --- | --- |
| Login and roles (User, Admin) | Phase 1 | FR-01, FR-09 |
| Room list and details | Phase 1 | FR-02, FR-08 |
| Calendar availability view | Phase 1 | FR-03 |
| Create / edit / cancel booking with conflict check | Phase 1 | FR-04 to FR-06 |
| Email confirmation | Phase 1 | FR-07 |
| Booking reports and export | Phase 2 | FR-10 |
| Recurring bookings | Phase 2 | FR-11 |
| Approval workflow | Phase 2 | FR-12 |
| Reminders, Outlook / calendar sync, check-in | Phase 2 | FR-07 |

!!! note "Open question"
    Confirm this split with LY Rithy against the analysis already agreed.

## 2.6 Feasibility

| Type | Assessment |
| --- | --- |
| Technical | Feasible with the department's existing web stack and test server |
| Operational | Simple workflow; minimal training needed |
| Economic | Built in-house; no licence cost beyond existing servers |
| Schedule | Phase 1 fits within the internship period ([section 8](timeline.md)) |
