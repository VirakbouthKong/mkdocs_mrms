# 4. Data Dictionary

Every table and column in the MRMS database (MySQL 8, InnoDB, utf8mb4), written from the [ERD](design.md#31-entity-relationship-diagram-erd).

- **Key:** PK = primary key, FK = foreign key (the table it points to), Unique = no two rows may have the same value.
- **Null:** Yes = the column may be empty.
- Times marked UTC are stored in UTC and shown in Phnom Penh time (UTC + 7).
- Rows are turned off with `is_active`, not deleted, except room photos, booking files and saved review messages.

## 4.1 People and Organisation

### locations

A site of the bank: an office such as the Head Office or a branch. Its province/city decides which Protocol and IT Lead serve its rooms, and which users can see and book them.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `name_en` | VARCHAR(100) | No | Unique | Name in English |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `description` | VARCHAR(1000) | Yes |  | Short description of the site |
| `address` | VARCHAR(200) | Yes |  | Street address |
| `province` | VARCHAR(30) | No |  | Province/city of the site |
| `map_query` | VARCHAR(500) | Yes |  | Text used to show the site on a map |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### departments

A department of a site.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `location_id` | INT UNSIGNED | No | FK → locations | The site the department belongs to |
| `name_en` | VARCHAR(100) | No |  | Name in English |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `head_user_id` | INT UNSIGNED | Yes | FK → users | Head of the department, who signs the request slip |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

Unique together: (location_id, name_en).

### divisions

A team inside a department. On the request slip it is the booker's office.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `department_id` | INT UNSIGNED | No | FK → departments | The department the division belongs to |
| `name_en` | VARCHAR(100) | No |  | Name in English |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `short_name` | VARCHAR(20) | Yes |  | Short name or abbreviation |
| `head_user_id` | INT UNSIGNED | Yes | FK → users | Head of the division, who signs the request slip |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

Unique together: (department_id, name_en).

### positions

A job position, such as Officer or Deputy Director.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `name_en` | VARCHAR(100) | No | Unique | Name in English |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### users

A person who can sign in. Every active user can book a room.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `staff_id` | VARCHAR(20) | No | Unique | Staff ID number |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `name_en` | VARCHAR(100) | No |  | Name in English |
| `title` | VARCHAR(20) | Yes |  | Title, such as Mr., Ms. or Dr.; printed in Khmer on the request slip |
| `division_id` | INT UNSIGNED | Yes | FK → divisions | The user's division, which gives their site and province/city, and so the rooms they can see and book; required for Staff, Protocol, IT Lead and IT Staff |
| `position_id` | INT UNSIGNED | No | FK → positions | The user's job position |
| `email` | VARCHAR(254) | No | Unique | Sign-in email, saved in lowercase |
| `secondary_email` | VARCHAR(254) | Yes |  | A second email address |
| `phone` | VARCHAR(20) | Yes |  | Phone number, shown to reviewers |
| `user_avatar` | VARCHAR(3000) | Yes |  | Where the profile photo file is stored; never sent by the API |
| `user_signature` | VARCHAR(3000) | Yes |  | Where the signature image is stored, for the request slip; never sent by the API |
| `email_notifications` | BOOLEAN | No |  | Whether the user wants emails. Notifications (FR-25) are not built yet, so no emails are sent so far |
| `last_login_at` | DATETIME | Yes |  | When the user last signed in (UTC) |
| `password_hash` | VARCHAR(255) | No |  | The password, stored only as an Argon2id hash; never sent by the API |
| `must_change_password` | BOOLEAN | No |  | The user must choose a new password at the next sign-in |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### roles

The six fixed roles. PROTOCOL was called PITIKA before 3 Dec 2026; migration `d8d03ca089fb` renamed it, and the PENDING_PITIKA status, in every table.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `code` | VARCHAR(50) | No | Unique | Code the system checks: ADMIN, ROOM_OWNER, STAFF, PROTOCOL, IT_LEAD or IT_STAFF |
| `name_en` | VARCHAR(100) | No |  | Name in English |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### user_roles

Which users hold which roles. A user can hold several roles.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `user_id` | INT UNSIGNED | No | PK, FK → users | The user |
| `role_id` | INT UNSIGNED | No | PK, FK → roles | The role given to the user |

## 4.2 Places and Rooms

### buildings

A building of a site.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `location_id` | INT UNSIGNED | No | FK → locations | The site the building belongs to |
| `name_en` | VARCHAR(100) | No |  | Name in English |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `short_name` | VARCHAR(20) | Yes |  | Short name or abbreviation |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

Unique together: (location_id, name_en).

### floors

A floor of a building.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `building_id` | INT UNSIGNED | No | FK → buildings | The building the floor belongs to |
| `floor_label` | VARCHAR(100) | No |  | Name of the floor, such as Floor 1 (one language only) |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

Unique together: (building_id, floor_label).

### categories

The kind of room, such as Team Room or Grand Hall.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `name_en` | VARCHAR(100) | No | Unique | Name in English |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### rooms

A meeting room that staff can book.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `name_kh` | VARCHAR(100) | No |  | Name in Khmer |
| `name_en` | VARCHAR(100) | No |  | Name in English |
| `door_code` | VARCHAR(50) | Yes |  | The room's own door code; secret, hidden in normal answers |
| `short_desc` | VARCHAR(200) | Yes |  | One-line description shown on room cards |
| `floor_id` | INT UNSIGNED | No | FK → floors | The floor the room is on |
| `category_id` | INT UNSIGNED | No | FK → categories | The kind of room |
| `room_owner_id` | INT UNSIGNED | Yes | FK → users | The room owner; required when the room is private |
| `capacity` | INT UNSIGNED | No |  | Number of seats (at least 1) |
| `size_sqm` | INT UNSIGNED | Yes |  | Floor area in square metres |
| `description` | VARCHAR(1000) | Yes |  | Longer description of the room |
| `start_time` | TIME | No |  | Opening time, the same every day (Phnom Penh time) |
| `end_time` | TIME | No |  | Closing time (Phnom Penh time); after the opening time |
| `is_private` | BOOLEAN | No |  | A private room: its owner also reviews bookings, and details are hidden from others |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

Unique together: (floor_id, name_en).

### room_photos

A photo of a room. Photos are really deleted when removed.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `room_id` | INT UNSIGNED | No | FK → rooms | The room in the photo |
| `url` | VARCHAR(3000) | No |  | Address of the full-size photo |
| `thumbnail_url` | VARCHAR(3000) | No |  | Address of the small preview |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### equipment

Equipment a room can have, such as a projector.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `name` | VARCHAR(200) | No | Unique | Name of the equipment (one language only) |
| `icon` | VARCHAR(1000) | Yes |  | Name of the icon shown next to it |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### room_equipment

Which rooms have which equipment.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `room_id` | INT UNSIGNED | No | PK, FK → rooms | The room |
| `equipment_id` | INT UNSIGNED | No | PK, FK → equipment | Equipment in the room |

## 4.3 Bookings

### bookings

One request to use one room, with 1 to 20 sessions.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `reference_code` | VARCHAR(20) | No | Unique | Code to name the booking on the phone or on paper: NBC-YY-NNNNN |
| `requester_id` | INT UNSIGNED | No | FK → users | The booker |
| `room_id` | INT UNSIGNED | No | FK → rooms | The booked room |
| `requester_info` | JSON | No |  | Copy of the booker's details at send time: names, staff ID, position, division, department, site, email and phone |
| `meeting_title` | VARCHAR(200) | No |  | Title of the meeting (3 to 200 letters) |
| `meeting_type` | VARCHAR(30) | No |  | INTERNAL, EXTERNAL, INTERNAL_WITH_GOVERNOR or EXTERNAL_WITH_GOVERNOR |
| `meeting_purpose` | VARCHAR(1000) | Yes |  | Agenda or notes |
| `attendees` | INT UNSIGNED | No |  | Number of people attending (1 to 100) |
| `private_justification` | VARCHAR(1000) | Yes |  | Why the booker needs someone else's private room (route R2 only) |
| `route` | VARCHAR(2) | No |  | Approval route chosen by the system when the booking is sent: R1, R2, R3 or R4 |
| `status` | VARCHAR(20) | No |  | PENDING_PROTOCOL, PENDING_OWNER, CONFIRMED, REJECTED or CANCELLED (SETUP_IN_PROGRESS for old rows only) |
| `confirmed_at` | DATETIME | Yes |  | When the booking was confirmed (UTC); the request slip is signed with this date |
| `cancelled_at` | DATETIME | Yes |  | When the booking was cancelled (UTC) |
| `cancel_reason` | VARCHAR(500) | Yes |  | Reason for cancelling, if given |
| `cancelled_by` | INT UNSIGNED | Yes | FK → users | Who cancelled: the booker or the Admin; empty when the system cancelled |
| `version` | INT UNSIGNED | No |  | Goes up by 1 on every change, so two people cannot change the booking at the same time |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### booking_sessions

One date and time span of a booking.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings | The booking |
| `room_id` | INT UNSIGNED | No | FK → rooms | Copy of the booking's room, so the clash check is fast |
| `date` | DATE | No |  | Date of the session (Phnom Penh time) |
| `start_time` | TIME | No |  | Start time (Phnom Penh time) |
| `end_time` | TIME | No |  | End time (Phnom Penh time); at least 15 minutes after the start |
| `is_blocking` | BOOLEAN | No |  | The session holds its time in the room; false once the booking is rejected or cancelled |

### booking_participants

A person invited to the meeting, by email. At most 50 per booking.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings | The booking |
| `email` | VARCHAR(254) | No |  | Email of the participant, saved in lowercase |

Unique together: (booking_id, email).

### booking_reviews

One review step of a booking.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings | The booking |
| `stage` | VARCHAR(10) | No |  | Review step: PROTOCOL or OWNER |
| `decision` | VARCHAR(15) | No |  | APPROVED, REJECTED or NOT_REQUIRED |
| `reviewer_id` | INT UNSIGNED | Yes | FK → users | Who reviewed; empty when no review was needed |
| `notes` | VARCHAR(1000) | Yes |  | Reviewer's notes, shown to the next step |
| `reviewed_at` | DATETIME | No |  | When the review was made (UTC) |
| `by_admin` | BOOLEAN | No |  | The Admin decided as a backup reviewer |

### booking_rejections

Why and by whom a booking was rejected. One per rejected booking.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings, Unique | The rejected booking |
| `rejected_by` | VARCHAR(10) | No |  | Who rejected: PROTOCOL, OWNER or SYSTEM (expired) |
| `actor_user_id` | INT UNSIGNED | Yes | FK → users | The user who rejected; empty when the system rejected it |
| `reason` | VARCHAR(1000) | No |  | Reason for the rejection |
| `by_admin` | BOOLEAN | No |  | The Admin rejected as a backup reviewer |
| `decided_at` | DATETIME | No |  | When the booking was rejected (UTC) |

### review_messages

A message a Protocol saved, to put into an approve note or a reject reason with one click. The other Protocols of the same province/city can use it, but only the one who saved it can delete it. Each Protocol keeps at most 100. Messages are really deleted when removed.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `user_id` | INT UNSIGNED | No | FK → users | The Protocol who saved it |
| `kind` | VARCHAR(10) | No |  | APPROVE (an approve note) or REJECT (a reject reason) |
| `label` | VARCHAR(60) | No |  | Short name shown in the list: the first line of the text |
| `text` | VARCHAR(1000) | No |  | The text put into the note; a reject reason has at least 5 characters, and the same text is saved once per kind |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### booking_door_passes

The door pass of a confirmed booking.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings, Unique | The booking |
| `passcode` | VARCHAR(10) | No |  | Door pass code: NBC- and 5 digits |
| `expires_at` | DATETIME | No |  | When the pass ends: the end of the last session (UTC) |

### booking_signers

A person on the request slip, copied when the booking is confirmed so old slips never change.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings | The booking |
| `role` | VARCHAR(20) | No |  | Box on the slip: MAKER (booker), OFFICE_HEAD, DEPARTMENT_HEAD or DIRECTOR |
| `user_id` | INT UNSIGNED | Yes | FK → users | The person who signs |
| `name_kh` | VARCHAR(100) | No |  | Their Khmer name at confirm time |
| `title` | VARCHAR(20) | Yes |  | Their title at confirm time |
| `signature_path` | VARCHAR(3000) | Yes |  | Where their signature image is stored |
| `signed_at` | DATETIME | No |  | When the box was signed: the confirm time (UTC) |

Unique together: (booking_id, role).

### booking_attachments

A document added to a booking by the booker. At most 3 per booking.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings | The booking |
| `file_name` | VARCHAR(255) | No |  | File name as uploaded, cleaned |
| `content_type` | VARCHAR(100) | No |  | File type, detected from the content: PDF, Word or Excel |
| `size_bytes` | INT UNSIGNED | No |  | File size in bytes (at most 10 MB) |
| `stored_path` | VARCHAR(500) | No |  | Where the file is stored, in a private folder |
| `uploaded_by` | INT UNSIGNED | No | FK → users | The user who added the file |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

## 4.4 Food and IT Support

### catering_packages

A food package a booker can pick. The Admin manages the list.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `name` | VARCHAR(200) | No | Unique | Name of the package |
| `description` | VARCHAR(1000) | Yes |  | What the package includes |
| `group` | VARCHAR(20) | Yes |  | BREAKFAST, MEALS, BREAKS, or empty for Other |
| `icon` | VARCHAR(1000) | Yes |  | Name of the icon shown next to it |
| `version` | INT | No |  | Goes up by 1 on every change, so two Admins cannot change it at the same time |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### catering_orders

The food asked for in one booking. Food is served at every session.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings, Unique | The booking |
| `packages` | JSON | No |  | Copy of the chosen packages at send time, as a list of {id, name}; no quantities |
| `remarks` | VARCHAR(1000) | Yes |  | Booker's notes, such as "no pork" |
| `approver_notes` | VARCHAR(1000) | Yes |  | Protocol's notes, shown to the kitchen |
| `decided_by` | INT UNSIGNED | Yes | FK → users | The Protocol who approved the booking and its food |
| `decided_at` | DATETIME | Yes |  | When the food was approved (UTC) |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### it_services

An IT service a booker can ask for. The Admin manages the list.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `name` | VARCHAR(200) | No | Unique | Name of the service |
| `description` | VARCHAR(1000) | Yes |  | What the service includes |
| `group` | VARCHAR(20) | Yes |  | SCREENS, SOUND, DEVICES, SUPPORT, or empty for Other |
| `icon` | VARCHAR(1000) | Yes |  | Name of the icon shown next to it |
| `version` | INT | No |  | Goes up by 1 on every change, so two Admins cannot change it at the same time |
| `is_active` | BOOLEAN | No |  | Off rows are kept but can no longer be picked; rows are turned off, not deleted |
| `sort_order` | INT | No |  | Position in lists; lower numbers come first |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### it_tickets

The IT work for one booking. It runs beside a confirmed booking and never holds it.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `booking_id` | INT UNSIGNED | No | FK → bookings, Unique | The booking |
| `requested_items` | JSON | No |  | Copy of the chosen IT services at send time, as a list of {id, name} |
| `special_requirements` | VARCHAR(1000) | Yes |  | Booker's notes for IT |
| `status` | VARCHAR(10) | No |  | RECEIVED, ASSIGNED or READY |
| `technician_notes` | VARCHAR(1000) | Yes |  | IT Lead's notes for the assigned staff |
| `forwarded_at` | DATETIME | Yes |  | When IT received the ticket: the moment the booking was confirmed (UTC) |
| `assigned_at` | DATETIME | Yes |  | When IT Staff were assigned (UTC) |
| `ready_at` | DATETIME | Yes |  | When the room was marked ready (UTC) |
| `ready_by` | INT UNSIGNED | Yes | FK → users | Who marked it ready: an assigned IT Staff member, or the IT Lead as a backup |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### it_ticket_staff

Which IT Staff are assigned to which IT ticket.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `ticket_id` | INT UNSIGNED | No | PK, FK → it_tickets | The IT ticket |
| `user_id` | INT UNSIGNED | No | PK, FK → users | An IT Staff member assigned to it |

## 4.5 Settings

### public_holidays

A public holiday. Booking on a holiday is allowed, with a warning.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `holiday_date` | DATE | No | Unique | Date of the holiday |
| `name_km` | VARCHAR(255) | No |  | Name in Khmer |
| `name_en` | VARCHAR(255) | Yes |  | Name in English |
| `remarks` | VARCHAR(1000) | Yes |  | Notes |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |

### slip_settings

Settings of the request slip. There is only one row.

| Column | Type | Null | Key | Meaning |
| --- | --- | --- | --- | --- |
| `id` | INT UNSIGNED | No | PK | Unique number of the row, given by the database |
| `director_user_id` | INT UNSIGNED | Yes | FK → users | The Director of Cabinet, who signs the slip |
| `address_kh` | VARCHAR(500) | No |  | Address printed at the foot of the slip, in Khmer |
| `created_at` | DATETIME | No |  | When the row was created (UTC) |
| `updated_at` | DATETIME | No |  | When the row last changed (UTC) |
