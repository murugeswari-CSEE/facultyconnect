## FacultyConnect

Real-time faculty availability system for colleges. Students can check whether a professor is in class, in cabin, in a meeting or out of office without walking to the cabin.

Professors update their status from an Android app. The system also sets "In Class" automatically by matching the current time against each professor's timetable. Changes appear on the student dashboard instantly, with no page refresh, using Socket.IO.

## Features
- **Android app (professors):** login, one-tap status (In Cabin / In Meeting / Out of Office), quick-location buttons, "Resume Automatic" button
- **Automatic status:** "In Class" is set by comparing the current time with the professor's timetable
- **Student dashboard (React):** colour-coded live status, updates instantly with no refresh
- **Admin portal:** manage professors, departments and timetables, with activity logs
- **Real-time updates** with Socket.IO

## Screenshots

| | | | |
|:---:|:---:|:---:|:---:|
| <img src="https://github.com/user-attachments/assets/8219fa05-15d1-499e-8975-d3a29a1b4973" width="180"> | <img src="https://github.com/user-attachments/assets/4653b986-112b-4f60-89ce-4ef0267465b0" width="180"> | <img src="https://github.com/user-attachments/assets/2481b131-410c-4373-b179-6181c9eafe39" width="180"> | <img src="https://github.com/user-attachments/assets/ca61c504-b673-4199-b598-1b55f41207e6" width="180"> |
| Screen 1 | Screen 2 | Screen 3 | Screen 4 |
| <img src="https://github.com/user-attachments/assets/36aa7044-b87d-4e5e-820e-b085746037dc" width="180"> | <img src="https://github.com/user-attachments/assets/c3c77bfa-eeae-49b0-ad3a-98a5b9e66c7e" width="180"> | <img src="https://github.com/user-attachments/assets/5069b78d-6b0f-4825-95eb-2c51a4a98cb6" width="180"> | |
| Screen 5 | Screen 6 | Screen 7 | |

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
- Add screenshots of the web dashboard and admin portal.
