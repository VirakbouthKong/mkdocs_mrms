# 6. Testing

!!! info "Draft: not done yet"
    The system is still being built. The automated tests run with each feature, but system testing and UAT have not started. The test results and the bugs list are still empty, and UAT is not signed off.

## 6.1 Test Strategy

| Level | What is tested | Tool | By |
| --- | --- | --- | --- |
| API tests (automated) | Every business rule in the API: routes, clash checks, permissions, statuses, files, request slip | pytest | Developer |
| Unit tests (automated) | Dashboard pages and components | Vitest | Developer |
| Browser tests (automated) | Main pages in a real browser: layout, booking pages, review | Playwright | Developer |
| System testing (manual) | The whole system against the requirements, using the test cases in 6.3 | Dashboard | Developer, IT team |
| User acceptance testing (UAT) | Real users do their real tasks on the test server | Dashboard | Booker, Protocol, room owner and IT Lead users; LY Rithy |

## 6.2 Automated Tests

| Suite | Tool | Tests | Last run | Result |
| --- | --- | --- | --- | --- |
| API | pytest | 2,416 | | |
| Dashboard unit | Vitest | about 1,090 (116 files) | | |
| Dashboard browser | Playwright | about 45 (19 files) | | |

How to run them:

```bash
# API tests (start MySQL first with: docker compose up -d)
cd meeting_room_api
.venv\Scripts\python -m pytest

# Dashboard unit tests and browser tests
cd meeting_room_api/admin_dashboard
npm run test:unit -- --run
npm run test:e2e
```

## 6.3 Test Cases

Manual test cases for system testing and UAT. The **Req.** column links each case to a requirement in [section 2.5](analysis.md#25-requirements). Write **Pass** or **Fail** and the date in the Result column.

### Sign in

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-01 | FR-01 | Sign in with a valid email and password | The user's home page opens (Staff: Find a room) | |
| TC-02 | FR-01 | Sign in with a wrong password several times | An error is shown each time; after too many tries, sign-in is blocked for a few minutes | |
| TC-03 | FR-01 | A new user signs in for the first time | The user must choose a new password before any other page opens | |

### Find a room and book

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-04 | FR-02 | Filter rooms by a date and a free time | Only rooms that are open and free at that time are listed | |
| TC-05 | FR-03 | View the schedule of a room that has another person's private booking | The booking shows as "Reserved (Private Session)"; its title and booker are hidden | |
| TC-06 | FR-04 | Book a free time in a shared room | Booking saved with a reference code (NBC-YY-NNNNN); status "Waiting for Protocol" | |
| TC-07 | FR-06 | Book a time that overlaps another booking in the same room | Refused: "This room is already booked from … to …" | |
| TC-08 | FR-06 | Book right after another booking (one ends 10:00, the next starts 10:00) | Allowed | |
| TC-09 | FR-06 | Book a session outside the room's opening hours | Refused: "This room is open from … to …" | |
| TC-10 | FR-06 | Book a session in the past, or one shorter than 15 minutes | Refused | |
| TC-11 | FR-06 | Book 21 sessions, or a date more than 90 days ahead | Refused | |
| TC-12 | FR-13 | Book on a public holiday, or with more attendees than seats | Allowed, with a warning | |
| TC-13 | FR-05 | Ask for food and IT help in a booking | Saved with the booking; the Protocol sees the food and IT asked for | |
| TC-14 | FR-11 | Attach a PDF, a Word and an Excel file, then a 4th file, a renamed .exe, and a file over 10 MB | The first three are accepted; the 4th, the wrong type and the too-large file are refused | |
| TC-38 | FR-26 | A Staff user opens Find a room, then opens the address of a room in another province/city | Only the rooms of their own province/city are listed; the other room is not found | |
| TC-39 | FR-26 | A user with no division opens Find a room; then the Admin gives the Staff role to a user with no division | No rooms are shown, with "You have no office yet"; the role is refused: "This role needs a division." | |

### Approval routes and review

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-15 | FR-07 | A room owner books their own private room, with no food or IT (route R3) | Confirmed at once, with a door pass | |
| TC-16 | FR-07, FR-15 | Book someone else's private room (route R2) | A justification is required; after the Protocol approves, the booking waits for the room owner; the owner's approval confirms it | |
| TC-17 | FR-14 | The Protocol approves a shared-room booking | Confirmed; the door pass is made; the food is approved with it | |
| TC-18 | FR-14 | The Protocol rejects a booking, first with no reason, then with a reason | With no reason: refused. With a reason: rejected, and the time is free again | |
| TC-19 | FR-14 | A Protocol opens a booking for a room in another province | Not found | |
| TC-20 | NFR-03 | Two Protocols approve the same booking at the same moment | Only one succeeds; the other sees "This booking changed. Reload it." | |
| TC-21 | FR-16 | A booking is still waiting when its first session starts | The system rejects it as expired | |
| TC-40 | FR-27 | A Protocol saves an approve note as a message and uses it on another booking; then a second Protocol of the same province/city opens the Approve box | The message is put into the note; the second Protocol sees it under Team with who saved it, and cannot delete it | |

### After booking

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-22 | FR-09 | Change the title and attendees before the first session; then try to change the room or time | Small changes saved, status unchanged; changing the room or time is refused | |
| TC-23 | FR-10 | Cancel your own booking; then a Protocol tries to cancel a booking | The booker's cancel works and frees the time; the Protocol cannot cancel (they reject instead) | |
| TC-24 | FR-12 | Open a booking before and after it is confirmed | The door pass is hidden before confirm and shown after | |
| TC-25 | FR-12 | On a confirmed booking, download the calendar file and the request slip | The calendar file opens with every session; the slip opens in Word with the Khmer date and the heads' signatures | |

### IT support

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-26 | FR-19, FR-20 | The IT Lead assigns IT Staff to a confirmed booking; one of the assigned IT Staff marks the room ready | The setup shows Ready with who marked it; the booking stays confirmed and keeps its door pass; the History names the IT Staff member | |
| TC-27 | FR-19 | The IT Lead tries to assign IT Staff from another province | Refused | |
| TC-28 | FR-21 | The room is not marked ready before the first session starts | The setup shows "Missed · not marked ready"; the booking stays confirmed | |
| TC-29 | FR-20 | IT Staff open My tasks; then an IT Staff member who is not assigned tries to mark the setup ready | Only the setups they are assigned to are shown, under To do and Done; the member who is not assigned gets not found | |

### Administration

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-30 | FR-23 | The Admin cancels an open booking; then tries a backup review in a province that has an active Protocol | The cancel works; the backup review is refused ("This site has an active Protocol. Ask them to decide.") | |
| TC-31 | FR-22 | The Admin saves a private room with no owner | Refused: "A private room needs an owner." | |
| TC-32 | FR-24 | The Admin adds a public holiday and a catering package, then turns the package off | Both appear; the turned-off package can no longer be picked in a new booking | |

### Usability

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-33 | NFR-08 | Use the dashboard on a phone-sized screen and in night theme | Every page is readable and usable | |

### Notifications

These cases can run once notifications are built.

| ID | Req. | Test case | Expected result | Result |
| --- | --- | --- | --- | --- |
| TC-34 | FR-25 | A booker sends a booking for a shared room | The Protocol of the room's province gets an email or Telegram message that a booking is waiting | |
| TC-35 | FR-25 | The Protocol approves one booking and rejects another with a reason | Each booker is told the result; the rejected booker also gets the reason | |
| TC-36 | FR-25 | The IT Lead assigns IT Staff to a confirmed booking | Each assigned IT Staff member is told about the task | |
| TC-37 | FR-25 | A user turns off email notifications, then a booking they sent is approved | No email is sent to that user | |

## 6.4 Bugs Found

Record each bug found during testing here.

| ID | Found in | What happened | Severity | Status |
| --- | --- | --- | --- | --- |
| | | | | |

## 6.5 UAT Sign-off Criteria

- All automated tests pass.
- All test cases in 6.3 pass.
- No open critical or high-severity bugs.
- A booker, a Protocol, a room owner and an IT Lead each complete their main tasks on the test server without help.
- LY Rithy signs off before the system goes live.
