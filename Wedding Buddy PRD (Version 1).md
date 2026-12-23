# Wedding Buddy: Product Requirements Document (Version 1)

Vishnu Vardhan · 23 December 2026

## 1. Overview

Wedding Buddy is a single web platform to manage everything about a wedding: events, tasks, guests, expenses, invitations, reminders, live streams and photos. It is a portfolio project, built to the standard of a real product and run on free services.

## 2. Goals

- Manage every wedding event in one place, each with its own schedule, tasks, guests and expenses.
- Track guests by family, not by individual.
- Show what was spent, on which event and by which host.
- Let guests take part without creating an account.

## 3. Users and access

| Role | Who | Access |
| --- | --- | --- |
| Host | Bride, groom and family | One active wedding at a time; can join another after it is completed |
| Organiser | Wedding planner or broker (optional) | Manages multiple weddings |
| Guest | Invited family | No login; sees only the events they are invited to |

- A host or an organiser can create a wedding. No approval is needed.
- Within a wedding, all hosts and the organiser have the same access.
- Permission to manage a wedding is given using the person’s email.

## 4. Features and requirements

### 4.1 Sign-up and login

- The sign-up page collects name, email, password and role (host or organiser).
- Users log in with email as the username, plus a password.
- Email verification and forgot password are sent through Gmail.
- There is no Google sign-in.

### 4.2 Events

- Users pick a predefined event (such as Haldi, engagement or reception) or add their own.
- Each event has a description and one or more sessions, each with a date, time and venue.
- Each venue has a Google Maps link for directions.

### 4.3 Tasks

- Each task belongs to an event and has a title, due date and status (pending or done).

### 4.4 Guests and RSVP

- Each record is one family: family name, one phone number, member count, side (bride or groom) and invited events.
- Hosts and the organiser add guests manually or upload an Excel or CSV file.
- Each wedding has one guest link and a QR code for it.
- A guest enters their phone number. It must be on the guest list; there is no OTP.
- RSVP is per event: coming or not, and how many. It is submitted once, and only hosts or the organiser can change it.
- Guests may add their email during RSVP.

### 4.5 Expenses

- Fields: purpose, amount, date, paid by and event (or General).
- Paid by is a dropdown of the hosts linked to that wedding. If a host repays a guest, the expense is recorded under that host.
- Charts show spend by event and spend by person.
- There are no budget limits.

### 4.6 Digital invitations

- Each event has its own invitation with the couple’s details, photos, date, time and venue.
- There are 3 to 5 default templates.
- A separate AI templates section appears only while free AI tokens are available.
- Invitations can be downloaded, shared through WhatsApp or other apps, and emailed once the guest’s email is known.

### 4.7 Reminders

| Trigger | Recipients | Channel |
| --- | --- | --- |
| Task due | Hosts and organiser | Gmail and in-website notification |
| Upcoming event | Hosts and organiser | Gmail and in-website notification |
| Upcoming event | Invited guests who gave an email | Gmail |

Reminders are sent one day before.

### 4.8 Live stream

- Hosts add a YouTube link for each stream under its event.
- Invited guests watch live, and view the recording afterwards, on the website.

### 4.9 Photo gallery

- Each event has its own folder.
- Invited guests, hosts and the organiser can upload, view and download photos. Videos are not allowed.
- Uploads appear immediately and are compressed automatically.
- There is no upload size limit in version 1.
- Only hosts and the organiser can delete photos.

## 5. Known limitations

- Anyone who has the guest link and knows an invited phone number can get in.
- Anyone who has a YouTube URL can watch that video outside the website.
- A personal Gmail account limits how many emails can be sent per day (roughly 500 recipients).
- Free photo storage is limited, even with compression.

## 6. Out of scope for version 1

- SMS and automated WhatsApp messages
- Google sign-in
- Budget limits, advance payments and balance tracking
- Vendor management
- Video uploads

## 7. Proposed technology

These are suggestions to confirm before development, based on using Java and web technologies.

| Part | Suggestion |
| --- | --- |
| Frontend | React with TypeScript |
| Backend | Java with Spring Boot |
| Database | MySQL |
| Email | Gmail SMTP |
| AI images | Cloudflare Workers AI free tier |
| Photo storage and hosting | To be chosen after comparing current free plans |

## 8. Build order

1. Sign-up, login, weddings and access.
2. Events, sessions, venues and tasks.
3. Guests, the guest link and RSVP.
4. Expenses and charts.
5. Photo gallery and live stream.
6. Invitations and reminders.

## 9. Success criteria

- A host can set up a wedding with events and guests without help.
- A guest can open the link, RSVP and upload a photo without an account.
- Guests never see tasks, expenses or events they are not invited to.
- Version 1 runs without paid services.
