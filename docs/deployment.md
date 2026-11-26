# 6. Deployment

## 6.1 Deployment Steps

1. Prepare the production server: OS updates, web server, runtime, database.
2. Configure HTTPS, firewall rules and the SMTP mail settings.
3. Create the production database and run the schema scripts.
4. Deploy the application build from the approved Git release.
5. Load initial data: room list, admin accounts, staff accounts.
6. Run a smoke test: log in, book, cancel, receive email.
7. Announce go-live to staff with a short user guide.

## 6.2 User Training

- A one-page user guide: how to find a room, book, edit and cancel.
- A short session or demo for admins on rooms, users and reports.

## 6.3 Go-Live Checklist

- [ ] UAT signed off by LY Rithy
- [ ] Production server ready and secured
- [ ] Database backed up before go-live
- [ ] Room and user data loaded and checked
- [ ] Email notifications working
- [ ] User guide sent to staff
- [ ] Rollback plan ready (restore previous state if go-live fails)
