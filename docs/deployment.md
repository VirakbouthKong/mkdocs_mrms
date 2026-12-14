# 8. Deployment

!!! info "Draft: not confirmed yet"
    The system is still being built and has not been deployed. The server, the web server and the steps on this page are a plan and may change.

## 8.1 What Is Deployed

| Part | What it is | Where it runs |
| --- | --- | --- |
| API | The Python (FastAPI) application, run by Uvicorn | Production server |
| Dashboard | The Vue app, built into static files (`npm run build`) | Web server |
| Database | MySQL 8.0 | Database server |
| File folders | Room photos (public); profile photos, signatures and booking files (private) | Production server, backed up |
| Documentation | This site, built into static files (`mkdocs build`) | Web server |

## 8.2 Server Details

| Item | Value |
| --- | --- |
| Server name / IP address | [to confirm] |
| Operating system | [to confirm] |
| Web server (serves the dashboard and passes `/api` to the API) | [to confirm] |
| Address staff will use | [to confirm] |
| HTTPS certificate | [to confirm] |
| Database server | [to confirm] |
| Backup location | [to confirm] |

## 8.3 Deployment Steps

1. **Prepare the server.** Install Python 3.12, MySQL 8.0 (character set `utf8mb4`, collation `utf8mb4_0900_ai_ci`) and the web server. Node.js 22.18 or later is needed only to build the dashboard.
2. **Get the code.** Check out the approved release from Git.
3. **Install the API.** Create a virtual environment and run `pip install -r requirements.txt`.
4. **Write the settings file (`.env`).**
    - `DATABASE_URL`: the production database.
    - `JWT_SECRET`: a new random value of at least 32 characters. Never reuse the development value.
    - `CORS_ORIGINS`: the address of the dashboard.
    - `UPLOAD_DIR`, `SIGNATURE_DIR`, `AVATAR_DIR`, `ATTACHMENT_DIR`: the file folders. Only `UPLOAD_DIR` may be public.
    - `FIRST_ADMIN_EMAIL`, `FIRST_ADMIN_PASSWORD`, `FIRST_ADMIN_STAFF_ID`: the first Admin account.
    - Keep the default booking limits (15 minutes, 20 sessions, 90 days, 3 files of 10 MB) unless the owner decides otherwise.
5. **Create the database.** Run `alembic upgrade head`, then `python -m scripts.seed` to add the six roles and the first Admin. On a database made before 3 Dec 2026, `alembic upgrade head` also renames the Pitika role and its values to Protocol.
6. **Start the API** as a service with `uvicorn app.main:app` (without `--reload`). The expiry job starts with it; a MySQL lock makes sure only one copy runs.
7. **Build the dashboard.** Set `VITE_API_URL` to the production API address, run `npm ci` and `npm run build`, and let the web server serve the `dist` folder.
8. **Turn on HTTPS** for the dashboard and the API.
9. **Load the real data** through the dashboard: sites, buildings, floors, rooms (photos, opening hours, owners of private rooms), departments and divisions with their heads, positions, users (each with a division) and roles, catering packages, IT services, public holidays and the request slip settings.
10. **Run a smoke test:** sign in, book a room, approve it as the Protocol, check the door pass and the request slip, then cancel it.
11. **Announce go-live** and share the [User Manual](user-manual.md).

!!! warning "Not for production"
    - Do not run the demo data scripts (`seed_demo`, `seed_bookings_demo`, `seed_mockup`) on the production database.
    - Do not copy the database settings from `docker-compose.yml`. They are tuned for development speed and can lose the last second of data in a crash.

## 8.4 User Training

| Who | Training |
| --- | --- |
| Staff (bookers) | [7.2 Staff](user-manual-staff.md): find a room, book, follow and cancel |
| Protocol | [7.3 Protocol](user-manual-protocol.md) and a short demo: To review, approve and reject, Food list, Room availability |
| Room owners | [7.4 Room Owner](user-manual-room-owner.md) and a short demo: reviewing bookings for their private rooms |
| IT Lead and IT Staff | [7.5 IT Lead](user-manual-it-lead.md), [7.6 IT Staff](user-manual-it-staff.md) and a short demo: IT setup, assigning staff, marking a room ready, My tasks |
| Admin | [7.7 Administrator](user-manual-admin.md) and a session on rooms, users, roles, lists, request slip settings and backup review |

## 8.5 Go-Live Checklist

- [ ] UAT signed off by LY Rithy
- [ ] Production server ready, secured and on HTTPS
- [ ] `JWT_SECRET` changed from the development value
- [ ] Database and file folders backed up before go-live
- [ ] Every site's province/city has an active Protocol (otherwise new bookings there are refused)
- [ ] Every Staff user has a division, so they can see rooms (`python -m scripts.list_staff_without_office` lists those who have none)
- [ ] Every private room has an owner
- [ ] Department and division heads and the Director of Cabinet set for the request slip
- [ ] No demo data in the production database
- [ ] Smoke test passed
- [ ] User Manual shared with every role (each role's page)
- [ ] Rollback plan ready: restore the backup and the previous release if go-live fails
