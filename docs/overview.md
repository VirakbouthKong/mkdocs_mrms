# 1. Project Overview

## 1.1 Background

NBC staff currently book meeting rooms informally, by phone, chat or a paper booking sheet posted outside each meeting room. This leads to double bookings, rooms reserved but not used, and no clear record of bookings.
To solve this, the IT Department built the NBC Meeting Room Booking System, one web-based platform for booking and managing meeting rooms across NBC.

## 1.2 Key Objectives

1. **Self-service booking:** Let staff find a free room and book it themselves from any computer or phone on the NBC network, at Headquarters or any Branch.
2. **No double bookings:** Prevent booking conflicts automatically.
3. **Approval workflow:** Send each booking to the right reviewer for approval or rejection.
4. **Food and IT support requests:** Let staff request food and IT support (printers, projectors, internet) in the same booking.
5. **Automatic documents:** Give each confirmed booking a door pass and a Khmer request slip (ប័ណ្ណស្នើ).
6. **Full booking records:** Record who booked, reviewed, rejected or cancelled each booking, along with attendees and meeting type (conference, meeting or training).
7. **Public holiday management:** Warn the Protocol when a booking falls on a public holiday or non-working day.
8. **Notifications:** Notify people by email, Telegram, calendar or alerts inside the system when a booking needs their action, changes or is coming up.
The system then automatically notifies the requester and the IT lead.

## 1.3 Scope

| In scope (version 1) | Out of scope |
| --- | --- |
| Sites, buildings, floors and rooms; departments, divisions, users and roles | Booking vehicles, equipment or desks |
| Find a room, and book it with clash checks | Attendance report: who attended each meeting (Phase 2) |
| Review by the Protocol and the room owner, with saved messages; expiry of undecided bookings | Reports, charts and an audit log (Phase 2) |
| Food and IT support requests; IT Staff assignment and marking the room ready | A backup approver among room owners (Phase 2) |
| Door pass, calendar file and request slip | Site closures and room repair dates (Phase 2) |
| Files on a booking; room availability page | Linking the door pass to a real door lock (Phase 2) |
| Notifications by email or Telegram | |

The full split between Phase 1 and Phase 2 is in [section 2.8](analysis.md#28-phase-1-and-phase-2-features).

## 1.4 Stakeholders and Users

| Role | Who | Interest |
| --- | --- | --- |
| Project owner | LY Rithy, BSG | Delivery, scope and approval |
| Developers | Kong Virakbouth, Mann Chealy | Analysis, design, build and testing |
| Admin | BSG / IT Department | Manages rooms, users, roles and lists; backup reviewer |
| Staff (bookers) | All staff | Find and book rooms in their own province/city |
| Protocol | One or more per province/city | Review bookings; see the day's food orders |
| Room owners | Owners of private rooms | Review bookings for their rooms |
| IT Lead and IT Staff | IT Department | Prepare rooms for bookings that ask for IT support |
