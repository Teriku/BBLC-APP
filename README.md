# Bible Baptist Learning Center (BBLC)

Android school portal for **parents**, **teachers**, and **admins** of Bible Baptist Learning Center.

Built with **Kotlin**, **Jetpack Compose**, and **Material 3**, plus a **totally free online Express API** (`server/`).

> Free cloud hosting guide: [`FREE_CLOUD_DEPLOY.md`](FREE_CLOUD_DEPLOY.md)

## Features

### Parent
- Children overview
- Grades by subject
- Attendance history
- Payment records with overdue alerts
- School announcements

### Teacher
- Class dashboard and roster
- Daily attendance view
- Gradebook by student
- Announcements

### Admin (School Office)
- Office hub with all campus functions
- Accounts, students, faculty, classes
- Enrollment desk, attendance office, grades desk
- Cashier / billing (issue invoices, mark overdue)
- Announcements, calendar, documents, messages
- Excuse approvals and school profile

## Free online server + cloud database

The app syncs with a free REST API backed by **MongoDB Atlas (free cloud DB)** when configured, and falls back to local demo data when offline.

### 1) Create free MongoDB Atlas database

1. Sign up at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) → Free **M0** cluster.
2. Create a DB user and allow network access (`0.0.0.0/0` for demo).
3. Copy the connection string (`mongodb+srv://...`).
4. In `server/`:

```bash
copy .env.example .env
```

Set:

```env
MONGODB_URI=mongodb+srv://USER:PASSWORD@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
MONGODB_DB=bblc
```

Details: [`server/README.md`](server/README.md)

### 2) Run API locally

```bash
cd server
npm install
npm start
```

- API: `http://localhost:3000`
- Health: `http://localhost:3000/health`
- Android emulator default URL: `http://10.0.2.2:3000/`

Login shows **Online · MongoDB Atlas cloud database** when Atlas is connected.

### 3) Deploy free on Render

1. Push this repo to GitHub.
2. In [Render](https://render.com) create a **Blueprint** from the repo (`server/render.yaml`).
3. Set env var `MONGODB_URI` to your Atlas URI.
4. Copy the public URL into `gradle.properties`:

```properties
API_BASE_URL=https://YOUR-SERVICE.onrender.com/
```

5. Rebuild the Android app.

## Demo logins

| Role    | Email               | Password    |
|---------|---------------------|-------------|
| Parent  | `parent@bblc.edu`   | `parent123` |
| Teacher | `teacher@bblc.edu`  | `teacher123`|
| Admin   | `admin@bblc.edu`    | `admin123`  |

## Requirements

- Android Studio Ladybug (or newer)
- JDK 17
- Node.js 18+ (for the API server)
- Android SDK 35
- Device/emulator on API 26+

## Open & run

1. Start the API (`cd server && npm start`), or deploy it on Render.
2. Open the `BBLC` folder in Android Studio.
3. Run the `app` configuration.

```powershell
.\gradlew.bat assembleDebug
.\gradlew.bat installDebug
```

## Project structure

```
app/src/main/java/com/bblc/app/
  data/model/          # Domain models
  data/remote/         # Retrofit API client
  data/repository/     # Local cache + online sync
  ui/                  # Parent / teacher / admin UI
server/                # Free Express API (local or Render)
```

## Brand

Navy `#0B1F3A` and gold `#C9A227` — **Faith · Learning · Character**.
