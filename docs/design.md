# 3. System Design

## 3.1 Entity Relationship Diagram (ERD)

The database has 30 tables, shown in two diagrams. Click a diagram to see it full size. Every column is described in [section 4, Data Dictionary](data-dictionary.md).

!!! note "Drawn before 3 December 2026"
    The diagrams do not show the `review_messages` table (the Protocol's saved messages) or the `it_tickets.ready_by` column (who marked IT ready) yet, and may still use the old word Pitika. The [Data Dictionary](data-dictionary.md) is up to date.

### Rooms, users and organisation

Sites, buildings, floors and rooms; users, their roles, positions, departments and divisions; and the request slip settings.

<figure markdown="span">
  ![ERD: rooms, users and organisation](images/erd/User_Room_Final.drawio.png)
  <figcaption>ERD 1: rooms, users and organisation (source: <a href="../images/User_Room_Final.drawio">User_Room_Final.drawio</a>)</figcaption>
</figure>

### Bookings

Bookings and their sessions, reviews, rejections, door passes, participants, request slip signers and files; food orders and IT tickets; and the lists the Admin keeps.

<figure markdown="span">
  ![ERD: bookings](images/erd/Booking.jpg)
  <figcaption>ERD 2: bookings, food and IT (source: <a href="../images/Booking.drawio">Booking.drawio</a>)</figcaption>
</figure>

### How to read the diagrams

| Mark | Meaning |
| --- | --- |
| PK | Primary key |
| FK | Foreign key: points to a row in another table |
| UQ | Unique: no two rows may have the same value |
| `?` | The column may be empty |
| enum | One of a fixed set of values |
| json | Structured data stored in one column |

`catering_packages` and `it_services` have no foreign keys. When a booking is sent, the chosen items are copied into the food order and IT ticket (`packages` and `requested_items`), so renaming or turning off an item later does not change old bookings. `public_holidays` is checked by date only, to warn the booker.

## 3.2 System Architecture

The system is a web application on the internal network. The dashboard runs in the browser and calls the API, which keeps all the rules and the data.

| Layer | Component | Role |
| --- | --- | --- |
| Presentation | Admin dashboard (Vue 3) in the browser | Pages for Staff, Protocol, room owner, IT and Admin |
| Application | API server (Python, FastAPI) | Sign-in, permissions, clash checks, approval routes, door pass, request slip |
| Data | MySQL database | Users, rooms, bookings, food and IT |
| Files | Folders on the server | Room photos (public); profile photos, signatures and booking files (private) |
| Background | Expiry job | Every minute, rejects bookings still waiting when their first session starts |
| Messages | Email server and a Telegram bot (not built yet) | Notifications when a booking needs someone or changes (FR-25) |

Notifications by email and Telegram are part of Phase 1 but are not built yet. Until they are, people see changes when they open a booking.

## 3.3 Context Diagram and Flowcharts

Click a diagram to see it full size.

### Context diagram

The system and the people and services it exchanges information with.

<figure markdown="span">
  ![Context diagram](images/flowcharts/1.MRBS_Contextual%20Diagram.png)
  <figcaption>Context diagram</figcaption>
</figure>

### Booking flowchart

From viewing a room and sending a request, through the Protocol's review, to food and IT setup and the final notice to the booker.

<figure markdown="span">
  ![Booking flowchart](images/flowcharts/2.MRBS_Flowchart.png)
  <figcaption>Booking flowchart</figcaption>
</figure>

### Private room flow

The extra steps when a booking is for someone else's private room: after the Protocol approves, the room owner decides.

<figure markdown="span">
  ![Private room flow](images/flowcharts/3.MRBS_Optional_For_Private.png)
  <figcaption>Private room flow</figcaption>
</figure>

!!! note "Reading these diagrams"
    These diagrams show the full intended process. Version 1 of the system differs in a few points:

    - **Names:** "MRBS" is the earlier name of MRMS. "Pityka" is the Protocol (called Pitika before 3 Dec 2026), and "Business" is the staff member who books the room.
    - **Notifications:** the notification steps are part of Phase 1 (FR-25, [section 2.8](analysis.md#28-phase-1-and-phase-2-features)) but are not built yet. Until they are, people see each change when they open the booking.
    - **Food:** the Protocol's approval approves the booking and its food together; there is no separate catering step.
    - **Also in version 1:** the door pass, an owner booking their own private room with no review (route R3), cancelling, and the system rejecting bookings that were not decided in time. See [section 2.6](analysis.md#26-approval-routes) and [section 3.4](#34-booking-statuses).

## 3.4 Booking Statuses

| Status | Shown as | Holds its time? | Final? |
| --- | --- | --- | --- |
| PENDING_PROTOCOL | Waiting for Protocol | Yes | No |
| PENDING_OWNER | Waiting for the room owner | Yes | No |
| CONFIRMED | Confirmed | Yes | No |
| COMPLETED | Completed (worked out when read, never saved) | – | Yes |
| REJECTED | Rejected | No | Yes |
| CANCELLED | Cancelled | No | Yes |

Only the booker or the Admin can cancel. A Protocol or room owner who does not want a booking rejects it instead. `SETUP_IN_PROGRESS` still exists for old bookings only; nothing new enters it.

## 3.5 Roles and Permissions

Every check runs on the server. A user who may not see a booking or a room gets "not found". "Their province" means the province/city of the user's own site, which comes from their division (rule R21).

| Action | Staff | Room owner | Protocol | IT Lead | IT Staff | Admin |
| --- | --- | --- | --- | --- | --- | --- |
| See and book rooms, and see their schedule | Their province | Their province, and own rooms | Their province | Their province | Their province | All |
| Send a booking; see, edit and cancel own bookings | Yes | Yes | Yes | Yes | Yes | Yes |
| See any booking's details | – | Own rooms | Their province | Bookings with IT, their province | Assigned tickets | All |
| Approve or reject step 1 | – | – | Their province | – | – | Backup |
| Approve or reject step 2 | – | Own private rooms | – | – | – | Backup |
| Cancel a booking that is not final | Own | – | – | – | – | Any |
| Assign IT Staff | – | – | – | Their province | – | – |
| Mark a setup ready | – | – | – | Their province (backup) | Assigned setups | – |
| See the door pass | Own, when confirmed | Own rooms | Their province | – | – | All |
| Download the request slip | Own, when confirmed | – | Their province | – | – | All |
| Add or remove files | Own booking, until confirmed | – | – | – | – | – |
| See food orders | – | – | Their province | – | – | All |
| Save and delete review messages | – | – | Own; uses their province's | – | – | – |
| Manage rooms, users, holidays, food and IT lists | – | – | – | – | – | Yes |

## 3.6 Main Screens

| Role | Home page | Pages |
| --- | --- | --- |
| Staff | Find a room | Find a room, Room details, Book a room (4 steps: Schedule, Meeting details, Food & IT, Review), My bookings |
| Protocol | To review | To review (Waiting, Approved, Rejected; saved messages when deciding), Bookings, Food list, Room availability |
| Room owner | To review | To review, Bookings |
| IT Lead | IT setup | IT setup (To assign, In progress, Ready) |
| IT Staff | My tasks | My tasks (To do, Done), with Mark ready |
| Admin | Rooms | Rooms, Sites, Buildings, Floors, Room types, Equipment; Departments, Divisions, Positions, Users, Roles; Public holidays, Catering packages, IT services, Request slip; Bookings, Food list, Room availability |

Every user also has **My profile**, for their password, profile photo and signature. A user with several roles sees the pages of all of them.

### UI mock-ups

The Figma mock-ups designed before the build. Click a mock-up to see it full size.

!!! note "Mock-ups and the real system"
    The mock-ups show the planned design. The real system looks different and follows the final requirements; for example, a private-room booking is reviewed by the Protocol first and then the room owner. Screenshots of the real system are in [section 5.6](implementation.md#56-screens-of-the-built-system).

#### Booker: shared rooms

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![Find a meeting room](images/mockup_ui/01-find-a-meeting-room.png){ loading=lazy }
  <figcaption>Find a meeting room</figcaption>
</figure>

<figure markdown="span">
  ![Room details and today's free times](images/mockup_ui/02-room-details.png){ loading=lazy }
  <figcaption>Room details and today's free times</figcaption>
</figure>

<figure markdown="span">
  ![Book a room: choose the schedule](images/mockup_ui/03-book-a-meeting-room.png){ loading=lazy }
  <figcaption>Book a room: choose the schedule</figcaption>
</figure>

<figure markdown="span">
  ![Booking receipt with the door pass](images/mockup_ui/04-booking-receipt.png){ loading=lazy }
  <figcaption>Booking receipt with the door pass</figcaption>
</figure>

<figure markdown="span">
  ![My bookings, with each booking's progress](images/mockup_ui/05-my-bookings.png){ loading=lazy }
  <figcaption>My bookings, with each booking's progress</figcaption>
</figure>

<figure markdown="span">
  ![Booking details](images/mockup_ui/06-booking-details.png){ loading=lazy }
  <figcaption>Booking details</figcaption>
</figure>

</div>

#### Booker: private rooms

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![Other private rooms and their owners](images/mockup_ui/07-other-private-rooms.png){ loading=lazy }
  <figcaption>Other private rooms and their owners</figcaption>
</figure>

<figure markdown="span">
  ![Private room details](images/mockup_ui/08-room-details-private-room.png){ loading=lazy }
  <figcaption>Private room details</figcaption>
</figure>

<figure markdown="span">
  ![Book a private room](images/mockup_ui/09-book-a-private-room.png){ loading=lazy }
  <figcaption>Book a private room</figcaption>
</figure>

<figure markdown="span">
  ![Booking receipt for a private room](images/mockup_ui/10-booking-receipt-private-room.png){ loading=lazy }
  <figcaption>Booking receipt for a private room</figcaption>
</figure>

<figure markdown="span">
  ![Private room booking details](images/mockup_ui/11-booking-details-private-room.png){ loading=lazy }
  <figcaption>Private room booking details</figcaption>
</figure>

</div>

#### Protocol

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![Review requests](images/mockup_ui/12-review-requests.png){ loading=lazy }
  <figcaption>Review requests</figcaption>
</figure>

<figure markdown="span">
  ![Review one booking request](images/mockup_ui/13-review-booking-request.png){ loading=lazy }
  <figcaption>Review one booking request</figcaption>
</figure>

<figure markdown="span">
  ![Room availability for the day](images/mockup_ui/14-room-availability.png){ loading=lazy }
  <figcaption>Room availability for the day</figcaption>
</figure>

</div>

#### Room owner

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![Private room requests](images/mockup_ui/15-private-room-requests.png){ loading=lazy }
  <figcaption>Private room requests</figcaption>
</figure>

<figure markdown="span">
  ![Room owner review](images/mockup_ui/16-room-owner-review.png){ loading=lazy }
  <figcaption>Room owner review</figcaption>
</figure>

</div>

#### IT support

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![IT support queue](images/mockup_ui/17-it-support-queue.png){ loading=lazy }
  <figcaption>IT support queue</figcaption>
</figure>

<figure markdown="span">
  ![Assign IT Staff](images/mockup_ui/18-assign-it-staff.png){ loading=lazy }
  <figcaption>Assign IT Staff</figcaption>
</figure>

</div>

#### Admin

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![Add a meeting room](images/mockup_ui/19-add-meeting-room.png){ loading=lazy }
  <figcaption>Add a meeting room</figcaption>
</figure>

</div>

## 3.7 Key Business Rules

The full list is in the Room Booking API Requirements (v3). These are the rules that shape the design most.

| ID | Rule |
| --- | --- |
| BR-SCH-01 | Every session fits inside the room's own opening and closing time |
| BR-SCH-02 | A session is at least 15 minutes long |
| BR-SCH-04 | Two sessions in the same room clash when new start < other end and new end > other start; back-to-back sessions are allowed |
| BR-SCH-05 | Waiting bookings hold their time too; rejected and cancelled ones do not |
| BR-SCH-08 | Clash checks run on the server in one transaction that locks the room |
| BR-SCH-10 | At most 20 sessions per booking, and none more than 90 days ahead |
| BR-PRV-01 | Another person's private-room booking is shown only as "Reserved (Private Session)" |
| BR-APR-02 | Rejecting always needs a reason |
| BR-DP-02 | The door pass is made when the booking is confirmed and ends with the last session |
| BR-EDT-03 | The room, sessions, food and IT cannot be changed after sending; cancel and book again |
| BR-IT-06 | If IT is not ready when the first session starts, the setup is missed; the booking stays confirmed |
| R6 | Every user with the Staff, Protocol, IT Lead or IT Staff role needs a division |
| R21 | Only the Admin sees every room. Everyone else sees and books only the rooms of their own site's province/city; a room owner also sees their own rooms. Bookings made before stay with their booker. |
