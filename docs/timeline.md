# 10. Timeline, Risks and Approval

!!! info "Draft: not confirmed yet"
    The system is still being built. Dates after 26 November 2026, the risks and the approval are not confirmed yet, and nothing on this page has been signed off.

## 10.1 Project Timeline

Dates up to 26 November 2026 come from the project's Git history and requirement files. Later dates are still to be agreed.

| Stage | Main output | Start | End |
| --- | --- | --- | --- |
| System analysis | Room and user requirements; booking requirements, reviewed with LY Rithy on 2 Nov; requirements v3 | [to confirm] | 26 Nov 2026 |
| System design | Room and user ERD; booking ERD; booking design; page designs and mock-ups | [to confirm] | 19 Nov 2026 |
| Implementation (Phase 1) | Rooms and users API, admin dashboard, booking API, pages for every role; notifications by email and Telegram (not built yet) | 22 Oct 2026 | [to confirm] |
| Testing | Automated tests written with each feature (from 22 Oct); system testing with the test cases in [section 6.3](testing.md#63-test-cases) | 22 Oct 2026 | [to confirm] |
| UAT | UAT sign-off by LY Rithy | [to confirm] | [to confirm] |
| Deployment | Live system and User Manual | [to confirm] | [to confirm] |
| Phase 2 | The features in [section 9.1](maintenance.md#91-phase-2-roadmap) | [to confirm] | [to confirm] |

## 10.2 Milestones

| Date | Milestone |
| --- | --- |
| 22 Oct 2026 | Project started: API for rooms, places, organisation and users |
| 26 Oct 2026 | Admin dashboard requirements approved; dashboard work started |
| 2 Nov 2026 | Booking requirements reviewed with LY Rithy |
| 3 Nov 2026 | Booking design (build specification) written |
| 4 Nov 2026 | Booking API finished; Admin booking actions added |
| 5–6 Nov 2026 | Protocol review pages; room owner and IT pages |
| 13 Nov 2026 | Khmer request slip (ប័ណ្ណស្នើ) |
| 16 Nov 2026 | Staff booking pages; files on a booking |
| 17 Nov 2026 | Room availability page |
| 19 Nov 2026 | IT setup made an add-on to a confirmed booking |
| 20 Nov 2026 | Screenshots of the built system taken |
| 26 Nov 2026 | Requirements v3; updated staff pages |
| 3 Dec 2026 | Pitika renamed Protocol and Office renamed Site; the Protocol's saved messages; IT Staff mark their setups ready |
| 7 Dec 2026 | Rooms by province/city: users see and book only the rooms of their own province/city |

## 10.3 Risks

| Risk | Impact | Mitigation |
| --- | --- | --- |
| Requirements change during development | Delay and rework | Every decision is logged in the requirements (v3); new requests go to Phase 2 |
| Internship ends before Phase 2 | Unfinished features | The code, requirements, tests and this documentation are handed over ([section 9.2](maintenance.md#92-handover)) |
| Test or production server not ready | Delay in UAT or go-live | Request server access early ([section 8.2](deployment.md#82-server-details)) |
| A province has no active Protocol | New bookings there are refused | Check every province has a Protocol before go-live ([section 8.5](deployment.md#85-go-live-checklist)) |
| A Staff user has no division | They see no rooms and cannot book | Give every user a division; run `scripts/list_staff_without_office.py` before go-live |
| Data loss | Bookings, signatures and files lost | Daily backups of the database and file folders, with a monthly restore test |
| Low user adoption | Informal booking by phone and chat continues | Announce go-live, train each role, stop using the old shared sheet |

## 10.4 Approval

| Role | Name | Signature | Date |
| --- | --- | --- | --- |
| Prepared by | Kong Virakbouth | | |
| Prepared by | Mann Chealy | | |
| Reviewed and approved by | LY Rithy | | |
