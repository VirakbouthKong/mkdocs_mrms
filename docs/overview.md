# 1. Project Overview

## 1.1 Background

Staff currently book meeting rooms informally, by phone, chat or a shared sheet. This leads to double bookings, rooms held but not used, and no clear record of who booked what. The project was started by LY Rithy in BSG to replace this with one web-based booking system.

## 1.2 Objectives

1. Let staff find a free room and book it themselves, from any computer or phone on the network.
2. Prevent double bookings automatically.
3. Send each booking to the right reviewer: the Pitika of the room's province, and the room owner for a private room.
4. Let staff ask for food and IT support in the same booking.
5. Give each confirmed booking a door pass and a Khmer request slip (ប័ណ្ណស្នើ).
6. Keep a record of who booked, reviewed, rejected or cancelled each booking.
7. Tell people by email or Telegram when a booking needs them or changes.

## 1.3 Scope

| In scope (version 1) | Out of scope |
| --- | --- |
| Offices, buildings, floors and rooms; departments, divisions, users and roles | Booking vehicles, equipment or desks |
| Find a room, and book it with clash checks | Attendance report: who attended each meeting (Phase 2) |
| Review by the Pitika and the room owner; expiry of undecided bookings | Reports, charts and an audit log (Phase 2) |
| Food and IT support requests; IT Staff assignment | A backup approver among room owners (Phase 2) |
| Door pass, calendar file and request slip | Office closures and room repair dates (Phase 2) |
| Files on a booking; room availability page | Linking the door pass to a real door lock (Phase 2) |
| Notifications by email or Telegram | |

The full split between Phase 1 and Phase 2 is in [section 2.8](analysis.md#28-phase-1-and-phase-2-features).

## 1.4 Stakeholders and Users

| Role | Who | Interest |
| --- | --- | --- |
| Project owner | LY Rithy, BSG | Delivery, scope and approval |
| Developers | Kong Virakbouth, Mann Chealy | Analysis, design, build and testing |
| Admin | BSG / IT Department | Manages rooms, users, roles and lists; backup reviewer |
| Staff (bookers) | All staff | Find and book rooms |
| Pitika | One or more per province | Review bookings; see the day's food orders |
| Room owners | Owners of private rooms | Review bookings for their rooms |
| IT Lead and IT Staff | IT Department | Prepare rooms for bookings that ask for IT support |
