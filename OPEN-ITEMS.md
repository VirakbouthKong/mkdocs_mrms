# Information Still Needed

This file is **not** part of the website. It lists everything the documentation still needs.
Write the answer under each item, or just send it to Claude, and the pages will be updated.

Last checked: 14 Dec 2026

---

## A. Server and environment (ask IT)

Pages: 8.2 Server Details, 5.5 Environments, 5.1 Technology Stack

- [ ] **A1. Production server name / IP address**
      Answer:
- [ ] **A2. Operating system** (for example Ubuntu 24.04, Windows Server 2022)
      Answer:
- [ ] **A3. Web server** (for example Nginx, IIS, Apache)
      Answer:
- [ ] **A4. Address staff will use** (for example https://mrms.nbc.gov.kh)
      Answer:
- [ ] **A5. HTTPS certificate** (who gives it, internal or public)
      Answer:
- [ ] **A6. Database server** (same machine as the API, or a separate one?)
      Answer:
- [ ] **A7. Backup location** (where daily backups are saved)
      Answer:
- [ ] **A8. Test (UAT) server**: is there one? If yes, its address and set-up
      Answer:

## B. Dates (you and LY Rithy)

Page: 10.1 Project Timeline

- [ ] **B1. Start date of System Analysis**
      Answer:
- [ ] **B2. Start date of System Design**
      Answer:
- [ ] **B3. End date of Implementation (Phase 1)**
      Answer:
- [ ] **B4. End date of Testing**
      Answer:
- [ ] **B5. UAT start and end dates**
      Answer:
- [ ] **B6. Go-live (deployment) date**
      Answer:
- [ ] **B7. Phase 2 start and end dates** (or "not planned yet")
      Answer:
- [ ] **B8. Your internship end date** (section 2.9 says Phase 1 fits inside the internship)
      Answer:

## C. Things to confirm with LY Rithy

- [ ] **C1. Phase 1 / Phase 2 split** (section 2.8). Is the list correct?
      Updated 30 Nov 2026: notifications by email or Telegram moved to Phase 1 (FR-25), although requirements v3 left them out (D-10); an attendance report was added to Phase 2. Confirm both, and say which events should send a notification. Added 14 Dec 2026: FR-26 (rooms by province/city) and FR-27 (the Protocol's saved messages) in Phase 1.
      Answer:
- [ ] **C2. Current process (As-Is)** (sections 1.1, 2.1, 2.2). Today staff book by phone, chat or a shared sheet. Is this true at NBC? Anything to add?
      Answer:
- [ ] **C3. The 6 meeting rooms** (section 2.1). The names, buildings, floors, seats and Shared/Private were taken from the demo data. Are they correct? Are there more rooms?
      Answer:
- [ ] **C4. Department name**. The site says "Business Support Group (BSG), IT Department". Is that correct?
      Answer:
- [ ] **C5. Who users contact for help** (bugs, forgotten password, no Protocol for a site). Section 9 says "BSG". Name, phone or Telegram group?
      Answer:
- [ ] **C6. Maintenance frequencies** (section 9): daily backup, weekly monitoring, monthly security updates, package updates every 3 months. OK?
      Answer:

## D. Pictures you need to make

- [ ] **D1. Use case diagram** (section 2.7). The page still says "will be added here". Make it in draw.io like your ERDs, export it as PNG and put it in `docs/images/`.
- [ ] **D2. Screenshot: a confirmed booking** with **Show door pass**, **Add to calendar** and **ប័ណ្ណស្នើ (Word)** (for User Manual 7.2.3).
- [ ] **D3. Screenshot: the Cancel booking box** with **Yes, cancel booking** / **Keep it** (for User Manual 7.2.4).
- [x] **D4. Screenshots of the Room owner and Admin pages.** Done 29 Nov 2026: screenshots 18 to 36 are in the User Manual (7.3 to 7.7). Section 5.6 (Implementation) still shows only Booker, Protocol and IT: add some of the new ones there if you want.
- [ ] **D5. More photos of Stung Siem Reap** (only the door sign so far).
- [ ] **D7. Retake screenshots after the 3 Dec 2026 changes.** Screenshots 02 to 36 still show the old words Pitika and Office. New screens to add: the Protocol's **Saved messages** beside Approve and Reject (7.3.5), the IT Staff **My tasks** with **To do**, **Done** and **Mark ready** (7.6), and **Find a room** for a user with no office (7.2.1).
- [ ] **D8. Update the diagrams.** The use case diagram (2.7) and the ERDs (3.1) still say Pitika. The use case diagram should also link IT Staff to marking the room ready and show FR-26 and FR-27; the booking ERD needs `review_messages` and `it_tickets.ready_by`.
- [ ] **D6. Screenshot 04 (Meeting details)** shows real Gmail addresses in "Invite by email". Retake it with demo addresses (for example `sokha@nbc.example`), or confirm it is OK to show.

## E. Filled in during testing (you)

- [ ] **E1. Automated test results** (section 6.2): date of the last run and pass/fail for each suite. Claude can run them for you.
- [ ] **E2. Test case results** TC-01 to TC-33 and TC-38 to TC-40 (section 6.3): Pass or Fail, and the date.
- [ ] **E3. Bugs found** (section 6.4).
- [ ] **E4. Signatures and dates** in 10.4 Approval (after LY Rithy approves).

## F. Git

- [ ] **F1. Git remote address** (GitHub, GitLab or a company server) to push the documentation to.
      Answer:
- [ ] **F2. Make the mock-up images smaller?** They are 13 MB of the 24 MB site. Claude can make lighter copies (yes / no).
      Answer:
