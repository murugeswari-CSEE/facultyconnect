## FacultyConnect

Real-time faculty availability system for colleges. Students check whether a professor is in class, in cabin, in a meeting or out of office, without walking to the cabin.

## Features
- **Android app (professors):** login, one-tap status (In Cabin / In Meeting / Out of Office), quick-location buttons, "Resume Automatic" button
- **Automatic status:** "In Class" is set by comparing the current time with the professor's timetable
- **Student dashboard (React):** colour-coded live status, updates instantly with no refresh
- **Admin portal:** manage professors, departments and timetables, with activity logs
- **Real-time updates** with Socket.IO

## Tech Stack
| Part | Tech |
|---|---|
| Mobile | Android Studio, Java, Retrofit |
| Web | React (Vite), Axios, Socket.IO client |
| Backend | Node.js, Express, Socket.IO, JWT |
| Database | MongoDB Atlas |
| Tools | Postman, Render, Git |

## Architecture
Android app -> Node/Express API -> MongoDB -> Socket.IO -> Student dashboard

A background watcher in the backend recomputes every professor's status every 30 seconds from the timetable and pushes changes to connected dashboards over Socket.IO.

## Folder structure
| Folder | What it is |
|---|---|
| `backend/` | Node.js + Express API, Socket.IO server, status watcher |
| `web-dashboard/` | React (Vite) student dashboard |
| `admin-portal/` | React (Vite) admin portal |
| `android-app/` | Android app for professors |

## Setup
**Backend**
```bash
cd backend
npm install
# create a .env file with: MONGO_URI, JWT_SECRET, ADMIN_EMAIL, ADMIN_PASSWORD
npm start
```

**Student dashboard**
```bash
cd web-dashboard
npm install
npm run dev
```

**Admin portal**
```bash
cd admin-portal
npm install
npm run dev
```

**Android:** open `android-app/` in Android Studio, set the API base URL, and run.

## API (sample)
| Method | Endpoint | Purpose |
|---|---|---|
| POST | /api/admin/login | Admin login (JWT) |
| GET | /api/professors | List professors with status |
| PUT | /api/professors/:id/status | Update status |

## Challenges Solved
- College Wi-Fi blocked phone-to-laptop traffic, so I used ADB reverse forwarding for testing and then deployed the backend to Render.
- Replaced geofencing with manual quick-location buttons after feedback.

## Status
Presented to external examiners and tested on their phones.

## Known limitations / planned work
- Admin routes still need JWT verification middleware (login issues a token, but routes do not yet check it).
- Add Redis caching for computed professor statuses.
- Add automated API tests.
- Add screenshots and a live demo link.

