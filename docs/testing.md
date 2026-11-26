# 5. Testing

## 5.1 Test Strategy

| Level | What is tested | By |
| --- | --- | --- |
| Unit testing | Functions such as the conflict check and validation | Developer |
| Integration testing | Modules working together (booking + email + audit) | Developer |
| System testing | Full system against FR and NFR lists | Developer / IT team |
| User acceptance testing (UAT) | Real users run real tasks on the test server | Selected staff, LY Rithy |

## 5.2 Test Cases

| ID | Test case | Expected result | Result |
| --- | --- | --- | --- |
| TC-01 | Log in with valid account | Dashboard opens | |
| TC-02 | Log in with wrong password | Error shown, no access | |
| TC-03 | Book a free slot | Booking saved, email sent | |
| TC-04 | Book a slot that overlaps another booking | Booking rejected with conflict message | |
| TC-05 | Book with end time before start time | Validation error | |
| TC-06 | Book a time in the past | Validation error | |
| TC-07 | Edit own booking | Changes saved, audit logged | |
| TC-08 | User tries to cancel another user's booking | Action blocked | |
| TC-09 | Admin adds a new room | Room appears in calendar | |
| TC-10 | Admin disables a room | Room cannot be booked | |
| TC-11 | Two users book the same slot at the same moment | Only one booking is saved | |
| TC-12 | Open the calendar on a phone | Page is usable and readable | |

## 5.3 UAT Sign-off Criteria

- All Phase 1 test cases pass.
- No open critical or high-severity bugs.
- UAT users confirm they can complete a booking without help.
- LY Rithy signs off before production deployment.
