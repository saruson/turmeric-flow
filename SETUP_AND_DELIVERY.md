# TurmericFlow — Android Mobile Application & Full-Stack Setup Guide

## 1. Architecture Overview
- **Frontend & Mobile UI (`apps/farm-management-platform`)**: Preserves the existing TurmericFlow React + Vite + TypeScript UI, turmeric colour palette, glass cards, SVG turmeric growth animations (`GrowField`), Framer Motion transitions, and all 6 role workspaces, enhanced for Android phones with a mobile bottom navigation bar, hardware back-button handling, offline caching & sync queue, and 4 languages (**English, Tamil, Hindi, Thanglish**).
- **Android Wrapper (`apps/farm-management-platform/android`)**: Capacitor 7 native Android project (`com.turmericflow.app`) integrating Camera, Filesystem, Local Notifications, Push Notifications, Preferences, Network, StatusBar, and App lifecycle.
- **Backend (`backend`)**: Node.js + Express.js REST APIs, JWT authentication, `bcryptjs` password hashing, Zod validation, `multer` file uploads (JPG, PNG, WebP, PDF), and role-based authorization.
- **Database (`backend/schema.sql`)**: MySQL / MariaDB relational schema with 34+ normalized tables, foreign keys, and indexes.
- **AI Engine (`backend/src/services/gemini.js`)**: Server-side Google Gemini API (`@google/genai`, `gemini-3.8-flash`) for soil lab certificate extraction/analysis, weed photo ID, crop growth analysis, leaf disease symptom detection, visual turmeric grading, work diary categorization, market outlook, and context-aware multilingual chatbot.

---

## 2. Database Setup (MySQL / MariaDB)
1. Start MySQL (e.g., XAMPP Control Panel -> Start **MySQL** on port `3306`, or standard MySQL Server).
2. Review `backend/.env.example` and configure `backend/.env`:
   ```env
   PORT=4000
   MYSQL_HOST=127.0.0.1
   MYSQL_PORT=3306
   MYSQL_USER=root
   MYSQL_PASSWORD=
   MYSQL_DATABASE=turmericflow
   JWT_SECRET=replace-with-strong-secret
   GEMINI_API_KEY=your_google_gemini_api_key
   GEMINI_MODEL=gemini-3.8-flash
   CORS_ORIGIN=*
   ```
3. Initialize the schema and seed the 6 demo stakeholder accounts:
   ```bash
   cd backend
   npm install
   npm run db:init
   ```
   Or import `backend/schema.sql` directly in phpMyAdmin / MySQL CLI.

### Demo Accounts (Password: `Turmeric@123`)
- **Farmer**: `farmer@turmericflow.demo`
- **Agricultural Worker**: `worker@turmericflow.demo`
- **Warehouse Owner**: `warehouse@turmericflow.demo`
- **Transporter**: `transporter@turmericflow.demo`
- **Buyer**: `buyer@turmericflow.demo`
- **Agriculture Department**: `expert@turmericflow.demo`

---

## 3. Google Gemini API Setup
1. Create an API key in Google AI Studio (`https://aistudio.google.com/`).
2. Add `GEMINI_API_KEY=...` to `backend/.env`.
3. **Never** place the API key in frontend code — all Gemini calls run securely through `/api/ai/*` and `/api/farmer/*` on the Node.js backend.

---

## 4. Running Backend & Frontend
```bash
# Terminal 1 — Backend API (http://localhost:4000)
cd backend
npm run dev

# Terminal 2 — Frontend Dev Server (http://localhost:8080)
cd apps/farm-management-platform
npm run dev
```

---

## 5. Android Studio & APK Generation
### Prerequisites
- Android Studio (includes JBR / JDK 17+ and Android SDK Platform 35)
- `apps/farm-management-platform/android/local.properties` pointing to your Android SDK (e.g. `sdk.dir=C\:\\Users\\HP\\AppData\\Local\\Android\\Sdk`)

### Build & Sync Commands
```bash
cd apps/farm-management-platform
npm run build
npx cap sync android
```

### Generate Debug APK via Command Line
```powershell
cd apps\farm-management-platform\android
$env:JAVA_HOME = "$env:USERPROFILE\.jdks\jdk-21.0.13.1+2"
.\gradlew.bat assembleDebug
```
The generated APK will be at:
`apps/farm-management-platform/android/app/build/outputs/apk/debug/app-debug.apk`

### Open in Android Studio
```bash
cd apps/farm-management-platform
npx cap open android
```
Then click **Build -> Build Bundle(s) / APK(s) -> Build APK(s)** or run directly on an Android Emulator or USB-connected Android phone.

### Connecting the Android App to the Local Backend
- **Android Studio Emulator**: Automatically defaults to `http://10.0.2.2:4000`.
- **Physical Android Phone (same Wi-Fi)**: Open **Settings -> Backend API Server** inside the app and set `http://<YOUR_PC_LAN_IP>:4000` (e.g. `http://192.168.1.25:4000`), then tap **Save Server URL**.
