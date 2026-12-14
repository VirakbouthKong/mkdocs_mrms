# 7.7 Administrator: Manage the System

This manual is for the Administrator. You keep the rooms, users and lists that everyone else uses. You are the only user who sees every room and every booking in every province/city. You can cancel a booking, or decide it when the Protocol or room owner cannot.

Your menu has a **Daily** group and four groups that fold open:

| Group | Pages |
| --- | --- |
| **Daily** | **Bookings**, **Food list**, **Room availability**, **Rooms** |
| **Places** | **Sites**, **Buildings**, **Floors** |
| **Catalog** | **Room types**, **Equipment**, **Catering packages**, **IT services**, **Public holidays** |
| **Organisation** | **Departments**, **Divisions**, **Positions**, **Request slip** |
| **People** | **Users**, **Roles** |

**Rooms** opens after you sign in. If you also have other roles, their pages are in the menu too.

## 7.7.1 How the List Pages Work

Every list page works the same way:

- Click **New …** at the top right (for example **New room**) to add an item. A form opens on the right. Fill it in and click **Create …**.
- Click a row to open it on the right. Change it (on **Rooms**, click **Edit** first), then click **Save changes**, or **Cancel** to leave it as it was.
- Use the search box and filters at the top to find an item.
- **Make an item inactive instead of deleting it.** Turn off its **Active** switch. The box that opens says what happens, for example that a room can no longer be booked. Old bookings keep it, and you can make it active again at any time.

Set the system up in this order, because each list uses the one before it:

1. **Places:** Sites, then Buildings, then Floors.
2. **Catalog:** Room types and Equipment, then **Rooms**.
3. **Organisation:** Departments, then Divisions, then Positions.
4. **People:** Users, and their roles.
5. **Catalog:** Catering packages, IT services and Public holidays. **Organisation:** Request slip.

## 7.7.2 Rooms

**Rooms** lists every room. Click **New room** to add one, or click a room to open it.

<figure markdown="span">
  ![Rooms](images/screenshots/28-admin-rooms.png){ loading=lazy }
  <figcaption>Rooms: every room with its place, seats, hours, owner and state</figcaption>
</figure>

The room form has these parts:

| Part | What to fill in |
| --- | --- |
| **Names** | The **Khmer name** and **English name** |
| **Place** | The **Site**, **Building** and **Floor** |
| **Room** | The **Room type**, **Seats** and **Size** |
| Opening hours | **Opening** and **Closing**. Bookings must be inside these hours. |
| **Access** | The **Door code** |
| **Private** | Turn on for a private room, then pick its **Owner**. The owner approves its bookings after the Protocol. A private room needs an owner. |
| **About** | A **Short description** and a **Description** |


<figure markdown="span">
  ![New room form](images/screenshots/29-admin-room-form.png){ loading=lazy }
  <figcaption>The New room form</figcaption>
</figure>

After the room is created, open it to add:

- **Photos:** click **Add photos**. The first photo is the cover shown on **Find a room**. Use **Make cover**, **Move earlier**, **Move later** and **Delete photo** to arrange them.
- **Equipment:** tick what is in the room under **Equipment in this room**. Staff filter rooms by it.

To stop a room being booked, for example during repairs, turn off the **Active** switch at the bottom of the open room. A room with future bookings cannot be made inactive: cancel them first.

<figure markdown="span">
  ![Room details](images/screenshots/30-admin-room-detail.png){ loading=lazy }
  <figcaption>An open room: the Details, Photos and Equipment tabs, Edit and the Active switch</figcaption>
</figure>

## 7.7.3 Places

| Page | What it holds |
| --- | --- |
| **Sites** | Each NBC site (an office, such as the Head Office or a branch), with its **Province/City**, **Address** and **Map text** (what to search on a map). The province/city decides which Protocol reviews the site's rooms, and which staff can see and book them. |
| **Buildings** | The buildings of each site |
| **Floors** | The floors of each building |

## 7.7.4 Catalog

| Page | What it holds |
| --- | --- |
| **Room types** | The kinds of room, such as Conference Room |
| **Equipment** | What a room can have, such as a projector or a TV |
| **Catering packages** | The food and drinks staff can tick in step 3 of a booking |
| **IT services** | The IT help staff can tick in step 3 of a booking |
| **Public holidays** | The holidays of each year, with their **Date**, **Khmer name** and **English name** |

- Changing or turning off a catering package or IT service does not change bookings already sent.
- A booking on a public holiday is still allowed. The booker and the Protocol see a warning.
- **Order** on a form sets where the item shows in lists.

## 7.7.5 Organisation

| Page | What it holds |
| --- | --- |
| **Departments** | Each department, its **Site** and its **Head** |
| **Divisions** | Each division, its **Department** and its **Head** |
| **Positions** | The job titles users can have |
| **Request slip** | The settings for the Word request slip (ប័ណ្ណស្នើ) |

A user's province/city comes from their division: division → department → site → province/city. If you move a division to another department, or a department to another site, its users' province/city changes with it. This decides which rooms a user can see and book, and which bookings a Protocol, IT Lead or IT Staff sees. In the **Departments** list, the departments of a site that is turned off come last.

On **Request slip**, choose the **Director of Cabinet**, who signs the director's box, and set the **Address line** printed at the foot of every slip (check the phone numbers). Each department and division signs with its own **Head**: click **Departments** or **Divisions** under **Heads** to set them.

<figure markdown="span">
  ![Request slip settings](images/screenshots/36-admin-request-slip.png){ loading=lazy }
  <figcaption>Request slip settings</figcaption>
</figure>

## 7.7.6 Users and Roles

### Add a user

<figure markdown="span">
  ![Users](images/screenshots/31-admin-users.png){ loading=lazy }
  <figcaption>Users: search by name, staff ID or email, and filter by role or department</figcaption>
</figure>

1. Open **Users** and click **New user**.
2. Fill in the name in Khmer and English, the **Staff ID**, **Email**, **Phone**, **Division** and **Position**. Every user who books needs a **Division**: it decides which rooms they see.
3. Copy the **Temporary password** at the bottom of the form and give it to the user. They must choose their own password the first time they sign in.
4. Click **Create user**. The user is created with no roles yet, and their **Roles** tab opens.
5. Tick their roles and click **Save roles**.

<figure markdown="span">
  ![New user form](images/screenshots/33-admin-new-user.png){ loading=lazy }
  <figcaption>The New user form. The temporary password is further down.</figcaption>
</figure>

| Role | Gives them |
| --- | --- |
| Staff | **Find a room** and **My bookings**, to book the rooms of their province/city. Needs a division. |
| Protocol | **To review**, **Bookings**, **Food list** and **Room availability** for their province/city. Needs a division. |
| Room owner | **To review** and **Bookings** for the private rooms they own |
| IT Lead | **IT setup** for their province/city. Needs a division. |
| IT Staff | **My tasks**. Needs a division. |
| Admin | Everything in this manual |

A user can have more than one role. You cannot remove your own Admin role.

<figure markdown="span">
  ![Roles tab](images/screenshots/32-admin-user-roles.png){ loading=lazy }
  <figcaption>A user's Roles tab: tick the roles, then Save roles</figcaption>
</figure>

!!! warning "Every site needs a Protocol"
    If no active Protocol has a division in a site's province/city, staff who book a room there see **"No reviewer for this site yet."** Give someone in that province/city the Protocol role.

!!! warning "Every Staff user needs a division"
    A user with no division has no site, so **Find a room** shows no rooms and asks them to contact you. Giving the Staff role to a user with no division is refused: **"This role needs a division."** To list the Staff users who have no division, run `python -m scripts.list_staff_without_office` in the API project folder.

### Reset a forgotten password

1. Open the user and set a **Temporary password**.
2. Click **Set password** and confirm.
3. Give the new password to the user.

They are signed out everywhere and must choose a new password the next time they sign in.

### When someone leaves

Make the user inactive with the **Active** switch. They can no longer sign in, and their bookings that have not ended are cancelled. Any private room they own loses its owner, so give the room a new owner. You cannot make yourself inactive.

### Roles

**Roles** lists the roles and how many users have each. You can change a role's Khmer and English names. Its code and what it allows never change.

## 7.7.7 Bookings: See, Cancel or Decide

**Bookings** lists every booking in every province/city. Use the search box and filters, including the province/city, to find one. Click a booking to open it.

The buttons at the bottom of the open booking depend on its status:

- **Cancel booking:** cancels a booking that is not yet over. The room is free again, and the booker sees your reason when they open the booking.
- **Approve** or **Reject:** decides a waiting booking as a backup reviewer. The box says **"You act for the room owner."** or **"You act for Protocol."**
    - A booking waiting for the **room owner**: you can always decide it.
    - A booking waiting for the **Protocol**: you can decide it only when the room's province/city has no active Protocol. Otherwise only **Cancel booking** is shown.

1. Click the button.
2. Write a reason or note (optional).
3. Click **Cancel booking**, **Approve** or **Reject** to confirm, or **Back** to leave it.

The booking's history records that the Administrator acted.

<figure markdown="span">
  ![Booking with Admin buttons](images/screenshots/34-admin-booking-actions.png){ loading=lazy }
  <figcaption>A booking waiting for the room owner: the Admin can cancel, reject or approve it</figcaption>
</figure>

<figure markdown="span">
  ![You act for the room owner](images/screenshots/35-admin-act-for-owner.png){ loading=lazy }
  <figcaption>Approving as a backup for the room owner</figcaption>
</figure>

Use the icons at the top of the open booking to download the calendar file or the request slip (Word).

## 7.7.8 Food List and Room Availability

These pages work as they do for the Protocol, for every province/city. See [7.3.8 Food List](user-manual-protocol.md#738-food-list) and [7.3.9 Room Availability](user-manual-protocol.md#739-room-availability).
