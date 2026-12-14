# 5. Implementation

## 5.1 Technology Stack

| Layer | Technology | Used for |
| --- | --- | --- |
| Frontend | Vue 3.5 with TypeScript 6 | The dashboard pages for every role |
| | Vite 8 | Development server and production build |
| | Vue Router 5, Pinia 4 | Page navigation; shared state such as the signed-in user |
| | Tailwind CSS 4, Lucide icons | Layout, NBC colours and icons |
| Backend | Python 3.12, FastAPI 0.159 | The REST API (`/api/v1`) with all business rules |
| | Pydantic 2 | Checking every request and answer |
| | SQLAlchemy 2.0, PyMySQL | Database access |
| | Alembic | Database migrations (every table change is a versioned script) |
| | Uvicorn | Runs the API |
| | Argon2id (argon2-cffi), PyJWT | Password hashing; sign-in tokens |
| | Pillow, python-docx | Room photos and signatures; the Khmer request slip (Word file) |
| Database | MySQL 8.0 (InnoDB, utf8mb4) | All data; run with Docker Compose during development |
| Testing | pytest, pytest-cov, httpx | API tests and test coverage |
| | Vitest, Vue Test Utils, Playwright | Dashboard unit tests and browser tests |
| Code quality | Ruff; ESLint, oxlint, vue-tsc | Python linting; TypeScript linting and type checks |
| Web server / OS | [to confirm] | Production server |
| Version control | Git | |
| Documentation | MkDocs with Material theme | This site |

## 5.2 Project Structure
### **Inside backend**

<div class="file-tree">
<div class="ft-head"><span class="ft-tag">BackEnd</span><code>meeting_room_api/</code></div>
<ul>
<li class="ft-dir ft-key"><span class="ft-name">admin_dashboard/</span><span class="ft-desc">The dashboard (frontend)</span></li>
<li class="ft-dir"><span class="ft-name">alembic/</span><span class="ft-desc">Database migrations</span></li>
<li class="ft-dir ft-key"><span class="ft-name">app/</span><span class="ft-desc">The application (API)</span></li>
<li class="ft-dir"><span class="ft-name">docker/mysql-init</span><span class="ft-desc">Creates the test database when MySQL first starts</span></li>
<li class="ft-file"><span class="ft-name">pyproject.toml</span><span class="ft-desc">Settings for the test and lint tools</span></li>
<li class="ft-file"><span class="ft-name">alembic.ini</span><span class="ft-desc">Settings for database migrations</span></li>
<li class="ft-file"><span class="ft-name">.env.example</span><span class="ft-desc">Example settings file (copy to .env)</span></li>
<li class="ft-file"><span class="ft-name">docker-compose.yml</span><span class="ft-desc">Runs the MySQL database in Docker</span></li>
<li class="ft-file"><span class="ft-name">requirements.txt</span><span class="ft-desc">Python packages to install</span></li>
<li class="ft-more"><span class="ft-name">…</span></li>
</ul>
</div>

### **Inside backend/app/**

<div class="file-tree">
<div class="ft-head"><span class="ft-tag">BackEnd</span><code>meeting_room_api/app/</code></div>
<ul>
<li class="ft-dir"><span class="ft-name">__pycache__/</span><span class="ft-desc">Compiled Python files, made automatically (not in Git)</span></li>
<li class="ft-dir"><span class="ft-name">assets/</span><span class="ft-desc">The NBC logo printed on the request slip</span></li>
<li class="ft-dir"><span class="ft-name">constants/</span><span class="ft-desc">Fixed lists: roles, booking statuses, provinces</span></li>
<li class="ft-dir"><span class="ft-name">models/</span><span class="ft-desc">The database tables (SQLAlchemy)</span></li>
<li class="ft-dir"><span class="ft-name">routers/</span><span class="ft-desc">The API endpoints (/api/v1/...), one file per area</span></li>
<li class="ft-dir"><span class="ft-name">schemas/</span><span class="ft-desc">What each request and answer must contain</span></li>
<li class="ft-dir"><span class="ft-name">services/</span><span class="ft-desc">The business rules: checks, approvals, request slip...</span></li>
<li class="ft-file"><span class="ft-name">__init__.py</span><span class="ft-desc">Marks app as a Python package (empty)</span></li>
<li class="ft-file"><span class="ft-name">config.py</span><span class="ft-desc">Reads the settings from .env</span></li>
<li class="ft-file"><span class="ft-name">db.py</span><span class="ft-desc">Connects to the MySQL database</span></li>
<li class="ft-file"><span class="ft-name">errors.py</span><span class="ft-desc">Error codes and the standard error answer</span></li>
<li class="ft-file"><span class="ft-name">expiry_runner.py</span><span class="ft-desc">Rejects waiting bookings when they start, every minute</span></li>
<li class="ft-file ft-key"><span class="ft-name">main.py</span><span class="ft-desc">Starts the API and loads every router</span></li>
<li class="ft-file"><span class="ft-name">middleware.py</span><span class="ft-desc">Gives every request an ID for the logs</span></li>
<li class="ft-file"><span class="ft-name">security.py</span><span class="ft-desc">Passwords, sign-in tokens and role checks</span></li>
</ul>
</div>

### **Inside frontend**

<div class="file-tree">
<div class="ft-head"><span class="ft-tag">FrontEnd</span><code>meeting_room_api/admin_dashboard/</code></div>
<ul>
<li class="ft-dir"><span class="ft-name">e2e/</span><span class="ft-desc">Browser tests (Playwright)</span></li>
<li class="ft-dir"><span class="ft-name">public/</span><span class="ft-desc">Files served as they are: the NBC logo</span></li>
<li class="ft-dir ft-key"><span class="ft-name">src/</span><span class="ft-desc">The application (dashboard)</span></li>
<li class="ft-file"><span class="ft-name">index.html</span><span class="ft-desc">The page that loads the app</span></li>
<li class="ft-file"><span class="ft-name">package.json</span><span class="ft-desc">Packages and commands (npm run dev, npm run build)</span></li>
<li class="ft-file"><span class="ft-name">vite.config.ts</span><span class="ft-desc">Settings for the development server and build</span></li>
<li class="ft-file"><span class="ft-name">tsconfig.json</span><span class="ft-desc">Settings for TypeScript</span></li>
<li class="ft-file"><span class="ft-name">.env.example</span><span class="ft-desc">Example settings file: the API address</span></li>
<li class="ft-more"><span class="ft-name">…</span></li>
</ul>
</div>

### **Inside frontend/src/**

<div class="file-tree">
<div class="ft-head"><span class="ft-tag">FrontEnd</span><code>meeting_room_api/admin_dashboard/src/</code></div>
<ul>
<li class="ft-dir"><span class="ft-name">__tests__/</span><span class="ft-desc">Unit tests (Vitest)</span></li>
<li class="ft-dir"><span class="ft-name">api/</span><span class="ft-desc">Calls to the backend API, one file per area</span></li>
<li class="ft-dir"><span class="ft-name">assets/</span><span class="ft-desc">Images: the Background picture on the sign-in screen</span></li>
<li class="ft-dir"><span class="ft-name">components/</span><span class="ft-desc">Parts used on several pages: booking details....</span></li>
<li class="ft-dir"><span class="ft-name">composables/</span><span class="ft-desc">Reusable page logic: live refresh, confirm boxes...</span></li>
<li class="ft-dir"><span class="ft-name">layouts/</span><span class="ft-desc">The frame around every page: side menu and top bar</span></li>
<li class="ft-dir"><span class="ft-name">router/</span><span class="ft-desc">Page addresses and which roles may open each page</span></li>
<li class="ft-dir"><span class="ft-name">stores/</span><span class="ft-desc">Data shared while the app is open: the signed-in user</span></li>
<li class="ft-dir"><span class="ft-name">styles/</span><span class="ft-desc">NBC colours, fonts and Tailwind setup</span></li>
<li class="ft-dir"><span class="ft-name">test-utils/</span><span class="ft-desc">Shared helpers for the unit tests</span></li>
<li class="ft-dir"><span class="ft-name">utils/</span><span class="ft-desc">Small helpers: labels, dates, file formats, icons</span></li>
<li class="ft-dir"><span class="ft-name">views/</span><span class="ft-desc">The pages: one file per page, such as Rooms or Review</span></li>
<li class="ft-file"><span class="ft-name">App.vue</span><span class="ft-desc">The top-level component that holds every page</span></li>
<li class="ft-file ft-key"><span class="ft-name">main.ts</span><span class="ft-desc">Starts the app: loads the styles, router and stores</span></li>
</ul>
</div>

## 5.3 Modules

Every module is in Phase 1. The API code is in `meeting_room_api/app`, and the dashboard in `meeting_room_api/admin_dashboard`.

| Module | What it does | Main API code |
| --- | --- | --- |
| Sign-in and profile | Sign in, sign out, change password, profile photo and signature; blocks repeated wrong passwords | `routers/auth.py`, `routers/me.py` |
| Places | Sites, buildings and floors | `routers/locations.py`, `buildings.py`, `floors.py` |
| Organisation and users | Departments, divisions, positions, roles and users | `routers/departments.py`, `divisions.py`, `users.py` |
| Rooms | Rooms, room types, photos, equipment and opening hours; each user sees only the rooms of their province/city (R21) | `routers/rooms.py`, `room_photos.py`, `equipment.py` |
| Find a room and schedules | Free-time search; each room's busy times; room availability page | `routers/room_schedule.py`, `room_day_schedule.py` |
| Booking | Send a booking with 1 to 20 sessions; clash check; approval route; small edits; cancel; calendar file | `routers/bookings.py`, `services/booking*.py` |
| Files on a booking | Add, list, download and remove PDF, Word and Excel files | `routers/booking_attachments.py` |
| Review | Protocol and room owner review; the Protocol's saved messages; Admin backup review and cancel | `routers/protocol_bookings.py`, `protocol_messages.py`, `owner_bookings.py`, `admin_bookings.py` |
| Expiry job | Every minute, rejects bookings still waiting when their first session starts | `expiry_runner.py`, `services/booking_expiry.py` |
| Food | Catering packages and the Protocol's daily food list | `routers/catering_packages.py`, `catering_orders.py` |
| IT support | IT services, IT tickets, assigning IT Staff, marking the room ready (by the IT Staff, or the IT Lead as a backup) | `routers/it_services.py`, `it_tickets.py`, `it_staff.py` |
| Request slip | The Khmer request slip (Word file) with the Khmer lunar date and the heads' signatures | `services/request_slip*.py`, `khmer_calendar.py` |
| Public holidays | Holiday list; a warning when booking on a holiday | `routers/public_holidays.py` |
| Notifications | Email and Telegram messages when a booking needs someone or changes (FR-25). **Not built yet.** Each user's email choice is already saved (`email_notifications`). | – |

## 5.4 Development Standards

These are the standards the code follows.

- **Rules on the server:** every check runs in the API. The dashboard only shows the API's own messages.
- **Safe database access:** all queries go through SQLAlchemy, so values are always passed as parameters, never pasted into SQL.
- **No double bookings:** the clash check runs inside one database transaction that locks the room row, so two people cannot book the same time at once.
- **No lost changes:** every booking has a version number. When two people change it at the same time, only the first succeeds; the other is asked to reload.
- **Times:** stored in UTC and shown in Phnom Penh time (UTC + 7). Session dates and times are Phnom Penh time.
- **Passwords and sign-in:** passwords are hashed with Argon2id. The access token lasts 15 minutes and is renewed automatically. Too many wrong passwords block sign-in for a while.
- **Files:** the file type is checked from its content, not its name. Booking files, profile photos and signatures are kept in private folders.
- **Database changes:** made only through Alembic migrations.
- **Tests and checks:** each business rule has at least one automated test. Ruff, ESLint and the TypeScript type check are used to keep the code clean.
- **Git:** every change is committed with a clear message.

## 5.5 Environments

| Environment | Purpose | Set-up |
| --- | --- | --- |
| Development | Developer's own computer | API on port 8000, dashboard on port 5173 (Vite), MySQL 8.0 in Docker on port 3307 |
| Test (UAT) | Testing and user acceptance | [to confirm] |
| Production | Live system for all staff, after approval | [to confirm] |

## 5.6 Screens of the Built System

Screenshots of the real system as built on 20 November 2026, using demo data. They were taken before the changes of 3 December 2026, so they show the old words Pitika and Office. Click any screenshot to see it full size. The earlier UI mock-ups are in [section 3.6](design.md#36-main-screens).

### Sign in

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![Sign in with email and password](images/screenshots/01-sign-in.png){ loading=lazy }
  <figcaption>Sign in with email and password</figcaption>
</figure>

</div>

### Booker

Any staff member can book a room. Booking takes 4 steps: Schedule, Meeting details, Food & IT, and Review.

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![Find a room](images/screenshots/02-booker-find-a-room.png){ loading=lazy }
  <figcaption>Find a room: every room with its photo, seats and free time, with filters</figcaption>
</figure>

<figure markdown="span">
  ![Step 1, Schedule](images/screenshots/03-booker-schedule.png){ loading=lazy }
  <figcaption>Step 1, Schedule: pick the session times on the week table</figcaption>
</figure>

<figure markdown="span">
  ![Step 2, Meeting details](images/screenshots/04-booker-meeting-details.png){ loading=lazy }
  <figcaption>Step 2, Meeting details: title, meeting type, people coming, invitations, agenda and files</figcaption>
</figure>

<figure markdown="span">
  ![Step 3, Food & IT](images/screenshots/05-booker-food-and-it.png){ loading=lazy }
  <figcaption>Step 3, Food & IT: pick food and drinks and IT help, with notes</figcaption>
</figure>

<figure markdown="span">
  ![Step 4, Review](images/screenshots/07-booker-review.png){ loading=lazy }
  <figcaption>Step 4, Review: check everything and send the request</figcaption>
</figure>

<figure markdown="span">
  ![My bookings](images/screenshots/06-booker-my-bookings.png){ loading=lazy }
  <figcaption>My bookings: each booking with its status, here waiting for the Protocol</figcaption>
</figure>

</div>

### Protocol

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![To review](images/screenshots/08-protocol-to-review.png){ loading=lazy }
  <figcaption>To review: bookings waiting for a decision, with Approve and Reject</figcaption>
</figure>

<figure markdown="span">
  ![Booking detail](images/screenshots/09-protocol-booking-detail.png){ loading=lazy }
  <figcaption>Booking detail: room, meeting, food, IT, files and history</figcaption>
</figure>

<figure markdown="span">
  ![Bookings](images/screenshots/10-protocol-bookings.png){ loading=lazy }
  <figcaption>Bookings: every booking in the province, with search and filters</figcaption>
</figure>

<figure markdown="span">
  ![Food list](images/screenshots/11-protocol-food-list.png){ loading=lazy }
  <figcaption>Food list: what to deliver, where and when, day by day</figcaption>
</figure>

<figure markdown="span">
  ![Room availability](images/screenshots/12-protocol-room-availability.png){ loading=lazy }
  <figcaption>Room availability: every room's day, hour by hour</figcaption>
</figure>

</div>

### IT Lead and IT Staff

<div class="room-gallery screens" markdown>

<figure markdown="span">
  ![IT setup](images/screenshots/13-it-setup.png){ loading=lazy }
  <figcaption>IT setup: confirmed bookings that need IT, waiting for staff</figcaption>
</figure>

<figure markdown="span">
  ![IT setup detail](images/screenshots/14-it-setup-detail.png){ loading=lazy }
  <figcaption>IT setup detail: the IT help and food asked for</figcaption>
</figure>

<figure markdown="span">
  ![Assign IT Staff](images/screenshots/15-it-assign-staff.png){ loading=lazy }
  <figcaption>Assign IT Staff: pick staff, with each person's other setups that day</figcaption>
</figure>

<figure markdown="span">
  ![My tasks](images/screenshots/16-it-my-tasks.png){ loading=lazy }
  <figcaption>My tasks: the setups an IT Staff member is assigned to</figcaption>
</figure>

<figure markdown="span">
  ![Ready](images/screenshots/17-it-setup-ready.png){ loading=lazy }
  <figcaption>Ready: setups marked ready, with the staff who did them</figcaption>
</figure>

</div>
