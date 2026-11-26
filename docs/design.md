# 3. System Design

## 3.1 Architecture

The system is a three-tier web application on the internal network.

```mermaid
flowchart LR
    U[Staff browser<br/>desktop / mobile] -->|HTTPS| A[Web app server<br/>business logic, auth, conflict check]
    A --> D[(Database<br/>users, rooms, bookings, audit log)]
    A -->|SMTP| M[Mail server<br/>confirmations, reminders]
```

| Layer | Component | Role |
| --- | --- | --- |
| Presentation | Web browser (desktop and mobile) | Calendar, booking forms, admin pages |
| Application | Web app server [framework to confirm] | Business logic, conflict check, authentication, email |
| Data | Relational database [DBMS to confirm] | Users, rooms, bookings, audit log |
| External | Mail server (SMTP) | Confirmation and reminder emails |

## 3.2 User Roles and Permissions

| Action | User | Admin |
| --- | --- | --- |
| View rooms and calendar | Yes | Yes |
| Create, edit, cancel own booking | Yes | Yes |
| Edit or cancel any booking | No | Yes |
| Manage rooms | No | Yes |
| Manage users and roles | No | Yes |
| View reports | No | Yes |

## 3.3 Booking Workflow

```mermaid
flowchart LR
    A[Log in] --> B[Pick room and time]
    B --> C{Slot free?}
    C -- yes --> D[Save booking]
    D --> E[Email confirmation]
    D -. logged in audit .-> F[(Audit log)]
    C -- no --> G[Show conflict]
    G -- pick another slot --> B
```

If the chosen slot overlaps an existing booking, the user picks another slot; otherwise the booking is saved and a confirmation is emailed. Phase 2 adds an approval step for restricted rooms before the save.

## 3.4 Data Model

```mermaid
erDiagram
    USERS ||--o{ BOOKINGS : makes
    ROOMS ||--o{ BOOKINGS : has
    BOOKINGS ||--o{ BOOKING_ATTENDEES : invites
    USERS ||--o{ BOOKING_ATTENDEES : attends
    USERS ||--o{ AUDIT_LOGS : performs
```

| Table | Key fields | Notes |
| --- | --- | --- |
| users | user_id (PK), staff_id, full_name, email, department, role, is_active | Role = User or Admin |
| rooms | room_id (PK), name, location, capacity, facilities, is_active | Facilities e.g. projector, TV, whiteboard |
| bookings | booking_id (PK), room_id (FK), user_id (FK), title, start_time, end_time, status, created_at | Status = Confirmed, Cancelled (Pending in Phase 2) |
| booking_attendees | booking_id (FK), user_id (FK) | Who is invited |
| audit_logs | log_id (PK), user_id (FK), action, booking_id, timestamp | Every create, edit, cancel |

## 3.5 Main Screens

1. Login
2. Dashboard: today's bookings and my upcoming bookings
3. Calendar: rooms by day / week, free slots highlighted
4. New / edit booking form
5. My bookings
6. Admin: rooms, users, reports

## 3.6 Business Rules

| ID | Rule |
| --- | --- |
| BR-01 | Two confirmed bookings for the same room cannot overlap: a new booking is rejected if `new.start < existing.end` and `new.end > existing.start` |
| BR-02 | End time must be after start time |
| BR-03 | Bookings cannot be made in the past |
| BR-04 | Bookings only within working hours [hours to confirm] |
| BR-05 | Only the owner or an admin can edit or cancel a booking |
| BR-06 | Cancelled bookings are kept for history, not deleted |
