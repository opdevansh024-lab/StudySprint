# StudySprint – Smart Study Planner

A clean, responsive, browser-based study planner and analytics dashboard built with HTML5, CSS3, Vanilla JavaScript, Chart.js, and LocalStorage.

## 1. Project Introduction

**StudySprint** helps students plan, log, and optimize their study sessions without accounts, logins, or backend dependencies. Everything runs directly in the browser and persists automatically in `localStorage`.

## 2. Problem Statement

Students often track their study hours in scattered notes or spreadsheets, making it hard to:
- See how much time they actually studied over the last 7 days.
- Spot neglected subjects before an exam.
- Identify low-confidence topics that need active revision.
- Measure progress against a weekly study-hours goal.

StudySprint solves this with a focused, zero-setup productivity dashboard that turns logged study sessions into actionable charts, smart alerts, and local rule-based study coaching.

## 3. Features

### Core Features
- **Add Study Session (`F1`)**: Record date, subject, positive minutes studied, confidence level (1–5), and optional notes with full client-side validation.
- **Study History (`F2`)**: View all saved sessions sorted newest-first, persisted in `localStorage` across page reloads and browser restarts.
- **Edit & Delete (`F3`)**: Edit any session via modal or delete with a confirmation dialog; all KPIs, charts, and alerts recalculate immediately.
- **Search & Filters (`F4`)**: Filter by subject, exact date, date range (`From Date` – `To Date`), or keyword search across subjects and notes, plus a one-click **Clear Filters** button.
- **Dashboard & Weekly Goal (`F5`)**:
  - Configurable weekly study-hours target.
  - Rolling 7-day total hours (today + previous 6 days).
  - Study time per subject (list + Chart.js bar chart).
  - Weakest subject indicator based on lowest recorded confidence.
  - Weekly goal progress percentage and progress bar.
- **Dynamic Smart Alerts (`F6`)**:
  - **Date-based subject reminder**: Flags subjects not studied in 2+ days (e.g., *"You haven't studied Science in 4 days."*).
  - **Weekly goal reminder**: Calculates exact hours remaining to hit the weekly target.
  - **Low-confidence priority alert**: Highlights subjects with low average confidence.

### Extra Features
- **Focus Timer**: Pomodoro & Deep Work presets (`25m`, `45m`, `60m`, `5m`) with Start, Pause, Reset, and one-click logging of elapsed minutes.
- **Exam Countdown**: Track upcoming exams with automatic days-remaining countdowns.
- **Study Streak Tracker**: Tracks current consecutive study days and longest streak.
- **Revision Reminders**: Flags subjects with low confidence (`< 3.0`) or `3+` days of inactivity.
- **Local Rule-Based Study Coach**: Generates actionable study recommendations directly from recorded data (explicitly rule-based, with no external AI APIs).
- **Personalized 7-Day Study Plan**: Builds a locally calculated 7-day schedule from recorded confidence ratings, inactivity gaps, upcoming exam dates, and weekly goal—showing each day's subject, suggested duration, and reason. Supports manual creation (when no study data exists yet), editing, removal, confirmation-gated completion, planned vs. completed progress tracking, and `localStorage` persistence (`studysprint_plan_v1`).
- **Quick Start / Quick Log**: From any incomplete planned session, launch the **Focus Timer** prefilled with its subject and planned duration, or use **Quick Log** to record actual minutes and confidence (1–5), automatically updating Study History, Dashboard KPIs, and marking the plan item complete.
- **Smart Daily Planner**: Configure available study minutes, start time, preferred session & break durations, and subjects with priorities (`High`, `Medium`, `Low`) and optional exam dates. Generates a sequential daily timetable strictly within available time—factoring in lower confidence ratings, less study time, upcoming exams, and priorities—with **Locally Generated** rule-based recommendations, timetable cards, `Mark Complete`/`Mark Pending`, edit/delete with time recalculation, real-time daily progress KPIs, and saved previous daily plans.
- **Light & Dark Mode + JSON Backup (Export & Import)**: Theme toggle persisted in `localStorage`, optional fictional sample data loader (never overwrites existing saved data), JSON backup export, validated JSON backup import with confirmation, and full data reset with empty states.

## 4. Technology Stack

- **HTML5**: Semantic structure across 7 application sections.
- **CSS3**: Custom properties for Light/Dark themes, CSS Grid & Flexbox, responsive mobile drawer.
- **Vanilla JavaScript (ES6+)**: Modular architecture (`storage.js`, `analytics.js`, `charts.js`, `app.js`).
- **LocalStorage**: Client-side persistence with safe local `YYYY-MM-DD` date handling.
- **Chart.js**: Interactive bar and horizontal confidence charts.

## 5. Setup Instructions

No build step, backend, or package installation is required:

1. Clone or download the `studysprint` folder.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari) — or serve the folder with any static HTTP server.
3. On a fresh install, StudySprint starts with an empty dashboard so you can log your own sessions right away—or click **Load Sample Data** (on the Dashboard, Study History empty state, or Settings) to explore with optional fictional data. Loading sample data will never overwrite existing saved data.

## 6. How LocalStorage Works

StudySprint stores all data locally in your browser under versioned keys:
- `studysprint_entries_v1`: Array of study session objects (`id`, `date`, `subject`, `minutes`, `confidence`, `notes`, `createdAt`).
- `studysprint_settings_v1`: User preferences (`weeklyGoalHours`, `theme`).
- `studysprint_exams_v1`: Array of upcoming exam countdown items (`id`, `subject`, `title`, `date`).
- `studysprint_plan_v1`: Array of 7-day planned study sessions (`id`, `date`, `subject`, `minutes`, `reason`, `source`, `completed`, `completedAt`, `loggedEntryId`).
- `studysprint_daily_plans_v1`: Array of saved daily timetables (`id`, `date`, `availableMinutes`, `sessionDuration`, `breakDuration`, `startTime`, `sessions`, `recommendations`).
- `studysprint_daily_prefs_v1`: Daily planner user preferences (`availableMinutes`, `sessionDuration`, `breakDuration`, `startTime`, `subjects`).
- `studysprint_initialized_v1`: Tracks first-run initialization. Fresh installs start empty without auto-seeding sample data.

Because all data lives in `localStorage`, your sessions remain intact after refreshing or reopening the browser. From **Settings**, you can export a JSON backup at any time or import a previously exported `.json` backup (validated entry-by-entry before requiring confirmation to replace existing data).

## 7. AI Tools Used

- **Antigravity AI Coding Assistant**: Used for architecture planning, modular JavaScript/CSS implementation, automated browser QA verification, and documentation.
- **In-App Study Coach**: Uses deterministic **local rule-based logic** (no external AI APIs or API keys).

## 8. Libraries Used

- **[Chart.js v4.4.7](https://www.chartjs.org/)** (loaded via jsDelivr CDN) for responsive bar charts.
- **[Inter Font](https://fonts.google.com/specimen/Inter)** (loaded via Google Fonts, with system-ui fallbacks).

## 9. Screenshots

### Desktop Dashboard (1280×800)
![StudySprint Desktop Dashboard](screenshots/dashboard.png)

### Study History & Filters (1280×800)
![StudySprint Study History](screenshots/history.png)

### Mobile Dashboard (375×812)
![StudySprint Mobile Layout](screenshots/mobile.png)
