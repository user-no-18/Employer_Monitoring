# Yo HRMX — Complete System Architecture Book

> **Version**: 1.0 · **Date**: March 4, 2026 · **Classification**: Internal Engineering Reference
> **Author**: Principal Architecture Review · **Project Codename**: Workfolio

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [System Purpose & Business Goals](#2-system-purpose--business-goals)
3. [High-Level Architecture](#3-high-level-architecture)
4. [Data Architecture](#4-data-architecture)
5. [Backend Deep Dive](#5-backend-deep-dive)
6. [Desktop Agent Deep Dive](#6-desktop-agent-deep-dive)
7. [Admin Portal Deep Dive](#7-admin-portal-deep-dive)
8. [Authentication Architecture](#8-authentication-architecture)
9. [Key Built-in Functions Reference](#9-key-built-in-functions-reference)
10. [Business Logic Encyclopedia](#10-business-logic-encyclopedia)
11. [Non-Functional Requirements](#11-non-functional-requirements)
12. [Rate Limiting & Throttling](#12-rate-limiting--throttling)
13. [Architectural Trade-offs](#13-architectural-trade-offs)
14. [Limitations](#14-limitations)
15. [Advantages](#15-advantages)
16. [Future Suggestions](#16-future-suggestions)

---

## 1. Executive Summary

**Yo HRMX** (internal codename: *Workfolio*) is a **three-tier employee time-tracking and workforce monitoring platform** designed for small-to-mid enterprises. It combines:

| Component | Technology | Role |
|-----------|-----------|------|
| **Backend API** | Express 5 + Prisma + SQLite | Central REST API server |
| **Desktop Agent** | Electron + Vite + React | Employee-facing tracker installed on workstations |
| **Admin Portal** | Next.js 15 (App Router) | Web-based management dashboard for HR/Admin |

The system tracks **shifts, breaks, idle time, application usage, browser URLs, and periodic screenshots**, providing administrators with real-time and historical workforce analytics.

---

## 2. System Purpose & Business Goals

### 2.1 Core Business Goals

| # | Goal | How the System Achieves It |
|---|------|--------------------------|
| 1 | **Workforce Accountability** | Automatic shift clock-in/out with idle detection and screenshot proof |
| 2 | **Attendance Management** | Late detection via configurable `maxClockInTime`, absent/present status tracking |
| 3 | **Productivity Monitoring** | Per-app usage tracking (Software vs Website), admin-tagged productive/unproductive apps |
| 4 | **Real-Time Visibility** | SSE push for instant threshold changes, 5s app-usage sync, live dashboard |
| 5 | **Compliance & Evidence** | Screenshots stored in OneDrive with full audit trail metadata |
| 6 | **Configurable Policies** | Org-wide settings (expected hours, max breaks, clock-in deadline) |

### 2.2 Functional Requirements

- **Employee clock-in/out** with shift lifecycle management
- **Break management** with 10-break daily hard limit
- **Idle detection** with configurable per-user threshold (default 60s grace period)
- **Screen lock detection** with automatic break start/end
- **Application & browser URL tracking** every 5 seconds
- **Periodic screenshot capture** every 10 minutes during working status
- **Screenshot → WebP conversion → OneDrive upload** pipeline
- **Admin CRUD** for users, teams, and org settings
- **Admin dashboards**: overview stats, attendance, activity timeline, app usage analytics, screenshot browser
- **App productivity tagging** (productive / neutral / unproductive)

---

## 3. High-Level Architecture

### 3.1 System Architecture Diagram

```
┌──────────────────────────────────────────────────────────────────┐
│                     ADMIN PORTAL (Next.js 15)                    │
│                     http://localhost:3000                         │
│  ┌─────────┐ ┌──────────┐ ┌────────────┐ ┌───────────────────┐  │
│  │Overview │ │Dashboard │ │Screenshots │ │Settings/Users/    │  │
│  │         │ │Activity  │ │App Usage   │ │Teams/Attendance   │  │
│  └────┬────┘ └────┬─────┘ └─────┬──────┘ └────────┬──────────┘  │
│       └──────────┬┘─────────────┘──────────────────┘             │
│                  │  REST API (JWT Admin Token)                    │
└──────────────────┼───────────────────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────────────────┐
│               BACKEND API SERVER (Express 5 + Prisma)            │
│               http://localhost:5000                               │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────────┐ │
│  │  Route Groups                                               │ │
│  │  /api/auth    → login, register, device-session             │ │
│  │  /api/time    → shift start/stop/break, status, SSE events  │ │
│  │  /api/time/idle → idle session start/end/today              │ │
│  │  /api/usage   → sync, all, historical, review-tags          │ │
│  │  /api/screenshots → upload (desktop→OneDrive pipeline)      │ │
│  │  /api/admin   → auth, users, teams, stats, settings,        │ │
│  │                  screenshots (browse + image proxy)          │ │
│  └─────────────────────────────────────────────────────────────┘ │
│  ┌────────────┐  ┌────────────┐  ┌─────────────────────────┐    │
│  │ SQLite DB  │  │ SSE Push   │  │ OneDrive (Azure Graph)  │    │
│  │ (Prisma)   │  │ (In-Memory)│  │ Screenshot Storage      │    │
│  └────────────┘  └────────────┘  └─────────────────────────┘    │
└──────────────────┬───────────────────────────────────────────────┘
                   │
                   ▼
┌──────────────────────────────────────────────────────────────────┐
│            DESKTOP AGENT (Electron + Vite + React)               │
│            Standalone Windows Application                        │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────────┐│
│  │ Main Process (Node.js)                                      ││
│  │  ├─ Idle Polling (1s interval, powerMonitor)                ││
│  │  ├─ Screen Lock Detection (lock-screen/unlock-screen)       ││
│  │  ├─ App Tracker (PowerShell + Win32 API, 5s poll)           ││
│  │  ├─ Screenshot Scheduler (10min interval → capture → upload)││
│  │  └─ Device-Flow Auth (deep link: workfolio://)              ││
│  ├──────────────────────────────────────────────────────────────┤│
│  │ Renderer Process (React)                                    ││
│  │  ├─ Login Page (device-flow browser delegation)             ││
│  │  ├─ Dashboard (shift timer, break toggle, idle pie chart)   ││
│  │  └─ SSE subscription for real-time threshold updates        ││
│  └──────────────────────────────────────────────────────────────┘│
└──────────────────────────────────────────────────────────────────┘
```

### 3.2 Communication Flows

```
Desktop ──POST /api/time/start──────────────► Backend (create Shift)
Desktop ──POST /api/time/break──────────────► Backend (toggle Break)
Desktop ──POST /api/time/idle/start─────────► Backend (open IdleSession)
Desktop ──POST /api/usage/sync─────(5s)─────► Backend (upsert AppUsage + DailyAppUsage)
Desktop ──POST /api/screenshots/upload(10m)─► Backend ──sharp──► OneDrive
Desktop ◄──SSE /api/time/events─────────────► Backend (idle-threshold-changed)
Website ──POST /api/auth/desktop-session────► Backend (deposit token for desktop)
Desktop ──GET  /api/auth/desktop-session/:code(2s poll)─► Backend (consume token)
Admin   ──GET  /api/admin/stats/overview────► Backend (workforce status)
Admin   ──GET  /api/admin/screenshots/items/:id/image──► Backend ──Graph API──► OneDrive
```

---

## 4. Data Architecture

### 4.1 Entity Relationship Diagram

```
┌───────────┐       ┌───────────┐       ┌──────────────┐
│   Team    │1────*│   User    │1────*│    Shift     │
│───────────│       │───────────│       │──────────────│
│ id (UUID) │       │ id (UUID) │       │ id (UUID)    │
│ name (UQ) │       │ email(UQ) │       │ userId (FK)  │
│ createdAt │       │ name      │       │ startTime    │
└───────────┘       │ password  │       │ endTime?     │
      │             │ role      │       │ isLate       │
      │             │ idleThres │       │ createdAt    │
      │             │ teamId?   │       └──────┬───────┘
      │             │ createdAt │              │
      │             │ updatedAt │         1────┤────1
      │             └─────┬─────┘              │
      │                   │              ┌─────┴────┐
      │              1────┤────1         │          │
      │                   │         ┌────┴───┐ ┌───┴────────┐
      │            ┌──────┴──────┐  │ Break  │ │IdleSession │
      │            │  AppUsage   │  │────────│ │────────────│
      │            │─────────────│  │shiftId │ │ shiftId    │
      │            │ userId (FK) │  │startTm │ │ startTime  │
      │            │ appName     │  │endTime?│ │ endTime?   │
      │            │ seconds     │  └────────┘ └────────────┘
      │            │ isForeground│
      │            │ syncedAt    │  ┌────────────────┐
      │            └─────────────┘  │ DailyAppUsage  │
      │                             │────────────────│
      │  ┌──────────────┐          │ userId (FK)    │
      └──┤  Screenshot  │          │ appName        │
         │──────────────│          │ date           │
         │ userId (FK)  │          │ activeSecs     │
         │ teamId? (FK) │          │ (UQ compound)  │
         │ requestId(UQ)│          └────────────────┘
         │ capturedAt   │
         │ status       │  ┌─────────────┐  ┌──────────────┐
         │ oneDrive*    │  │ OrgSettings │  │ AppReviewTag │
         │ inputBytes   │  │─────────────│  │──────────────│
         │ outputBytes  │  │ id=singleton│  │ appName (UQ) │
         └──────────────┘  │ expected*   │  │ tag          │
                           │ maxBreaks   │  └──────────────┘
                           │ maxClockIn  │
                           └─────────────┘
```

### 4.2 Model Summary

| Model | Records | Purpose |
|-------|---------|---------|
| `Team` | Low cardinality | Organizational grouping |
| [User](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/App.tsx#7-12) | ~10-500 | Employees with configurable idle thresholds |
| [Shift](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/api.ts#86-90) | Grows daily | Clock-in/out sessions with late detection |
| [Break](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/api.ts#81-85) | ~3-10/shift | Timed break periods within shifts |
| [IdleSession](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/api.ts#124-128) | Variable | Idle periods detected by desktop agent |
| [AppUsage](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/preload.js#81-82) | Ephemeral snapshot | Live foreground/background app state (replaced every sync) |
| `DailyAppUsage` | Grows daily | Historical app time bucketed by date (compound unique) |
| [Screenshot](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/screenshotUploader.js#25-34) | ~6/hour/user | Metadata for OneDrive-stored screenshots |
| `OrgSettings` | Singleton | Global work-time policies |
| `AppReviewTag` | Admin-managed | Productivity classification for apps |

---

## 5. Backend Deep Dive

### 5.1 Technology Stack

| Layer | Technology | Version |
|-------|-----------|---------|
| Runtime | Node.js | ≥18 |
| Framework | Express | 5.2.1 |
| ORM | Prisma Client | 5.22.0 |
| Database | SQLite | File-based ([dev.db](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/prisma/dev.db)) |
| Auth | jsonwebtoken + bcryptjs | JWT (HS256) |
| Image Processing | sharp | 0.34.5 |
| Cloud Storage | Microsoft Graph API (OneDrive) | v1.0 |
| API Docs | swagger-ui-express | 5.0.1 |
| HTTP Client | axios | 1.13.6 |

### 5.2 API Route Map

| Method | Endpoint | Auth | Purpose |
|--------|----------|------|---------|
| `POST` | `/api/auth/login` | None | Unified login (admin env-check → employee DB) |
| `POST` | `/api/auth/register` | None | Create employee (seed/admin) |
| `POST` | `/api/auth/desktop-session` | None | Website deposits session for desktop |
| `GET` | `/api/auth/desktop-session/:code` | None | Desktop polls for session (single-use) |
| `GET` | `/api/time/status` | JWT | Current shift status + org settings |
| `GET` | `/api/time/events` | JWT (query) | SSE stream for real-time pushes |
| `POST` | `/api/time/start` | JWT | Start shift (with late detection) |
| `POST` | `/api/time/break` | JWT | Toggle break on/off |
| `POST` | `/api/time/stop` | JWT | End shift |
| `GET` | `/api/time/history` | JWT | Recent shift history |
| `POST` | `/api/time/idle/start` | JWT | Open idle session |
| `POST` | `/api/time/idle/end` | JWT | Close idle session |
| `GET` | `/api/time/idle/today` | JWT | Today's idle sessions + total |
| `POST` | `/api/usage/sync` | JWT | Desktop pushes app usage snapshot |
| `GET` | `/api/usage/all` | Admin | Live app usage for all users |
| `GET` | `/api/usage/historical` | Admin | Date-range aggregated usage |
| `GET/PUT` | `/api/usage/review-tags` | Admin | App productivity tags CRUD |
| `POST` | `/api/screenshots/upload` | JWT | Desktop uploads screenshot → WebP → OneDrive |
| `GET/PUT` | `/api/admin/settings` | Admin | Org-wide settings singleton |
| `CRUD` | `/api/admin/users` | Admin | Employee management |
| `CRUD` | `/api/admin/teams` | Admin | Team management |
| `GET` | `/api/admin/stats/overview` | Admin | Workforce status dashboard |
| `GET` | `/api/admin/stats/user/:id` | Admin | Individual user activity |
| `GET` | `/api/admin/screenshots/*` | Admin | Drill-down browse (teams→users→images) |

### 5.3 Screenshot Upload Pipeline

```
Desktop Capture (PNG, PowerShell CopyFromScreen)
       │
       ▼ Base64 encode
POST /api/screenshots/upload { imageBase64, capturedAt, deviceId, display }
       │
       ├─ 1. Validate payload (≤20MB, valid base64)
       ├─ 2. Strip data-URL prefix, detect MIME via magic bytes
       ├─ 3. Convert to WebP via sharp (quality: 80)
       ├─ 4. Resolve user's OneDrive folder: "{Name} _ {Team}"
       ├─ 5. Create Screenshot metadata row (status: PROCESSING)
       ├─ 6. Azure OAuth2 client_credentials → access_token
       ├─ 7. Ensure user folder exists under root (findOrCreate)
       ├─ 8. PUT file to Graph API /drive/items/{folder}:/{file}:/content
       ├─ 9. Update row → status: UPLOADED + OneDrive metadata
       └─ 10. Return success with screenshot details
       
       On failure → row updated to status: FAILED + failureReason
```

### 5.4 App Usage Sync (Delta Algorithm)

```
Desktop sends: { active: {name}, usage: [{name, seconds}, ...] }
       │
       ├─ 1. Normalize names (URL → hostname, desktop → cleaned display name)
       ├─ 2. Dedupe by lowercase key, sum seconds for collisions
       ├─ 3. Mark foreground app (isForeground = true)
       ├─ 4. Fetch previous AppUsage snapshot from DB
       ├─ 5. Calculate delta per app: current.seconds - previous.seconds
       │      ├─ Negative delta (app restart) → use current value
       │      ├─ Zero delta → skip
       │      └─ Cap at MAX_DELTA (3600s) to prevent inflation
       ├─ 6. DELETE all old AppUsage rows for user
       ├─ 7. INSERT fresh snapshot rows
       └─ 8. UPSERT each delta into DailyAppUsage (atomic increment)
```

---

## 6. Desktop Agent Deep Dive

### 6.1 Technology Stack

| Layer | Technology |
|-------|-----------|
| Shell | Electron (main + renderer) |
| UI Framework | Vite + React + TypeScript |
| OS APIs | `powerMonitor` (idle), Win32 via PowerShell |
| Protocol | `workfolio://` custom URL scheme |
| HTTP | axios (tracker sync) + fetch (renderer API) |

### 6.2 Process Architecture

```
┌─────────────────────── Electron Main Process ───────────────────────┐
│                                                                     │
│  ┌─────────────┐  ┌───────────────┐  ┌──────────────────────────┐  │
│  │ Idle Poller  │  │ Screen Lock   │  │ App Tracker (tracker.js)│  │
│  │ (1s interval)│  │ Detector      │  │ (5s interval)            │  │
│  │ powerMonitor │  │ lock-screen   │  │ PowerShell + Win32 API   │  │
│  │ .getSystem   │  │ unlock-screen │  │ EnumWindows + UIAutomation│ │
│  │ IdleTime()   │  │               │  │ → sync to backend        │  │
│  └──────┬───────┘  └───────┬───────┘  └────────────┬─────────────┘  │
│         │ IPC              │ IPC                   │ IPC             │
│  ┌──────┴──────────────────┴───────────────────────┴──────────────┐  │
│  │                    preload.js (contextBridge)                   │  │
│  │  window.electronAPI = { onIdleStart, onIdleEnd,                │  │
│  │    onScreenLocked, onScreenUnlocked, getAppUsage,              │  │
│  │    setIdleThreshold, openLogin, onAuthCallback, ... }          │  │
│  └────────────────────────────┬────────────────────────────────────┘  │
│                               │                                      │
│  ┌────────────────────────────┴────────────────────────────────────┐  │
│  │ Screenshot Scheduler (10min)                                    │  │
│  │  → Check work status → Capture (PowerShell) → Upload to backend │  │
│  └─────────────────────────────────────────────────────────────────┘  │
├──────────────────────────────────────────────────────────────────────┤
│                    Renderer Process (React)                          │
│  ┌──────────────┐  ┌──────────────────────────────────────────────┐  │
│  │  Login Page   │  │  Dashboard                                  │  │
│  │  Device-flow  │  │  Shift timer, break toggle, idle pie chart  │  │
│  │  browser auth │  │  SSE subscription for threshold updates     │  │
│  └──────────────┘  └──────────────────────────────────────────────┘  │
└──────────────────────────────────────────────────────────────────────┘
```

### 6.3 App Tracker — Win32 Integration

The tracker uses an **embedded PowerShell script** that calls native Win32 APIs through C# interop:

| Win32 API | Purpose |
|-----------|---------|
| `EnumWindows` | Iterate all top-level windows |
| `IsWindowVisible` | Filter to visible windows only |
| `GetWindowText` | Read window titles |
| `GetWindowThreadProcessId` | Map window → process |
| `GetForegroundWindow` | Identify active/focused app |
| `UIAutomation` | Extract browser address bar URLs |

**Browser URL Extraction**: For Chrome, Edge, Brave, Firefox — uses `System.Windows.Automation` to find `Edit` controls matching address bar patterns (`AutomationId` matches `address|urlbar` or [Name](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/usage.ts#80-86) matches common address bar labels).

### 6.4 Screenshot Capture

Uses PowerShell with `System.Drawing.Graphics.CopyFromScreen()`:
- Captures the **monitor the cursor is currently on** (multi-monitor aware)
- Saves as PNG to temp file → reads into buffer → deletes temp file
- Capture occurs only when [getWorkStatus()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/screenshotUploader.js#16-24) returns `'working'`

---

## 7. Admin Portal Deep Dive

### 7.1 Technology Stack

| Layer | Technology |
|-------|-----------|
| Framework | Next.js 15 (App Router) |
| Styling | Tailwind CSS |
| Charts | Recharts |
| State | React hooks (custom data hooks) |

### 7.2 Admin Pages

| Page | Route | Purpose |
|------|-------|---------|
| Overview | `/admin/overview` | Aggregate stats cards, workload, top apps, late/absent lists |
| Dashboard | `/admin/dashboard` | Per-user shift activity and timeline |
| Activity | `/admin/activity` | Detailed user activity view |
| Timeline | `/admin/timeline` | Visual shift timeline |
| Attendance | `/admin/attendance` | Late arrivals, absences, attendance rates |
| App Usage | `/admin/app-usage` | Per-user app analytics with Recharts |
| Review Apps | `/admin/review-apps` | Tag apps as productive/neutral/unproductive |
| Screenshots | `/admin/screenshots` | Drill-down: Teams → Users → Screenshots |
| Users | `/admin/users` | CRUD employee management |
| Teams | `/admin/teams` | CRUD team management |
| Settings | `/admin/settings` | Org-wide policies (expected hours, max breaks, clock-in time) |

### 7.3 Custom React Hooks

| Hook | File | Purpose |
|------|------|---------|
| `useAdminAuth` | [hooks/admin/useAdminAuth.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useAdminAuth.ts) | Admin JWT token management |
| `useAdminDashboard` | [hooks/admin/useAdminDashboard.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useAdminDashboard.ts) | Dashboard data aggregation |
| `useAttendanceData` | [hooks/admin/useAttendanceData.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useAttendanceData.ts) | Attendance stats and lists |
| `useOrgSettings` | [hooks/admin/useOrgSettings.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useOrgSettings.ts) | Read/update org settings |
| `useOverviewData` | [hooks/admin/useOverviewData.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useOverviewData.ts) | Overview page data aggregation |
| `useTeams` | [hooks/admin/useTeams.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useTeams.ts) | Team CRUD state |
| `useUserActivity` | [hooks/admin/useUserActivity.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useUserActivity.ts) | Individual user shift/idle data |
| `useUsers` | [hooks/admin/useUsers.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/admin/useUsers.ts) | User list and CRUD |
| `useAuth` | [hooks/useAuth.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/useAuth.ts) | Employee-side auth |
| `useDashboardData` | [hooks/useDashboardData.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website/hooks/useDashboardData.ts) | Employee dashboard data |

---

## 8. Authentication Architecture

### 8.1 Dual-Role JWT System

```
                    POST /api/auth/login
                           │
                    ┌──────┴──────┐
                    │ Check .env  │
                    │ ADMIN_EMAIL │
                    │ ADMIN_PASS  │
                    └──────┬──────┘
                     match? │
                ┌──────────┤──────────┐
                │ YES                  │ NO
                ▼                      ▼
         JWT {role: ADMIN}      Prisma: findUnique
         expiresIn: 8h          bcrypt.compare
                                       │
                                  JWT {userId}
                                  expiresIn: 30d
```

- **Admin**: Env-based credentials (no DB row), 8-hour JWT
- **Employee**: DB-stored bcrypt hash, 30-day JWT (survives weekends)

### 8.2 Device-Flow Authentication

```
Desktop                    Browser (Website)              Backend
  │                              │                          │
  ├─ Generate UUID ────────────► │                          │
  │  (deviceCode)                │                          │
  │                              │                          │
  ├─ shell.openExternal ────────►│                          │
  │  localhost:3000/login         │                          │
  │  ?desktopCode={uuid}         │                          │
  │                              │                          │
  │                              ├─ User logs in ──────────►│
  │                              │  POST /auth/login         │
  │                              │◄── JWT token ────────────│
  │                              │                          │
  │                              ├─ POST /auth/desktop-session
  │                              │  {code, token, id, name} │
  │                              │                          │
  ├─ Poll every 2s ─────────────────────────────────────────►│
  │  GET /auth/desktop-session/:code                        │
  │◄─ {token, id, name, email} (single-use, TTL 5min) ─────│
  │                                                          │
  ├─ localStorage.set(wf_token)                              │
  └─ setTrackerAuthToken(token)                              │
```

---

## 9. Key Built-in Functions Reference

### 9.1 Desktop (Electron Main Process)

| Function | File | Description |
|----------|------|-------------|
| [startIdlePolling()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/main.js#153-204) | [main.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/main.js) | 1s interval polling `powerMonitor.getSystemIdleTime()`. Emits `idle-start`/`idle-end` IPC on state transitions. Suppresses during screen lock |
| [startScreenLockDetection()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/main.js#207-246) | [main.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/main.js) | Listens `powerMonitor.on('lock-screen'/'unlock-screen')`. Auto-ends idle if locked while idle, sends IPC to renderer for auto-break |
| [handleDeepLink(url)](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/main.js#105-118) | [main.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/main.js) | Parses `workfolio://` deep links for auth callback. Focuses window and dispatches to renderer |
| [recordActiveWindow()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js#332-419) | [tracker.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js) | Executes PowerShell script → enumerate visible windows → resolve app names → detect foreground → accumulate usage seconds → sync to backend |
| [getRunningApps()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js#294-318) | [tracker.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js) | Spawns `powershell.exe` with embedded C# interop script → returns JSON array of visible window info |
| [getKeyForApp(app)](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js#319-330) | [tracker.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js) | For browsers: extracts normalized hostname from URL. For desktop apps: uses `APP_NAME_OVERRIDES` map or cleaned `DisplayName` |
| [syncDataToBackend(data)](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js#420-450) | [tracker.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js) | POST to `/api/usage/sync` with auth token. Runs on 5s interval |
| [captureCurrentMonitorPng()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/screenshotCapture.js#50-83) | [screenshotCapture.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/screenshotCapture.js) | PowerShell `CopyFromScreen()` → temp PNG → read buffer → delete temp |
| [runCaptureCycle()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/screenshotScheduler.js#36-89) | [screenshotScheduler.js](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/screenshotScheduler.js) | Checks work status → captures → uploads. Only runs during `'working'` status. Guards against concurrent cycles |

### 9.2 Desktop (Renderer — React)

| Function | File | Description |
|----------|------|-------------|
| [subscribeToThresholdEvents()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/api.ts#136-173) | [api.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/api.ts) | Opens SSE `EventSource` to `/api/time/events?token=...`. Listens for `idle-threshold-changed` events. Auto-reconnects |
| [handleResponse()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/api.ts#15-32) | [api.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/src/api.ts) | Central 401 handler: clears localStorage, fires `wf:session-expired` custom event → triggers App-level logout |

### 9.3 Backend

| Function | File | Description |
|----------|------|-------------|
| [normalizeName()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/usage.ts#80-86) | [usage.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/usage.ts) | Converts raw app/URL input to canonical form: URLs → `hostname[:port]`, desktop apps → cleaned display name |
| [cleanDesktopName()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop/electron/tracking/tracker.js#235-246) | [usage.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/usage.ts) | Strips `®™©`, `.exe`, bit markers, version numbers, year suffixes from app names |
| [parseUrlLike()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/usage.ts#29-55) | [usage.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/usage.ts) | Smart URL parser that avoids misclassifying `.exe` files as domains. Adds `http://` prefix to host-like values |
| [uploadWebpToOneDrive()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/lib/oneDriveUpload.ts#335-397) | [oneDriveUpload.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/lib/oneDriveUpload.ts) | Full pipeline: get Azure token → ensure user folder → PUT file via Graph API |
| [downloadOneDriveFileById()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/lib/oneDriveUpload.ts#398-433) | [oneDriveUpload.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/lib/oneDriveUpload.ts) | Fetches screenshot binary from OneDrive via Graph API for admin preview (handles redirects) |
| [pushThresholdUpdate()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/lib/sseClients.ts#26-38) | [sseClients.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/lib/sseClients.ts) | Instant SSE push to specific user's desktop connection when admin changes idle threshold |
| [detectImageMime()](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/screenshots.ts#32-62) | [screenshots.ts](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend/src/routes/screenshots.ts) | Magic-byte detection for PNG, JPEG, WebP, GIF, BMP via buffer header inspection |

---

## 10. Business Logic Encyclopedia

### 10.1 Idle Detection Logic

```
Time ──►  0s        60s (threshold)        Activity resumes
          │          │                       │
          │ Grace    │ Idle counting begins   │ Idle ends
          │ period   │                       │
          │ (ignored)│ idle-start IPC        │ idle-end IPC
          │          │ startTime = now-60s    │
          │          │                       │
          │          │ POST /idle/start       │ POST /idle/end
          │          │ {startTime: T-60s}    │
```

- **Grace period**: First `IDLE_THRESHOLD_SECS` (default 60s, admin-configurable per user) of inactivity is NOT counted
- **Mutual exclusion**: Idle is NOT tracked during breaks or screen lock
- **Only closed sessions counted**: Frontend sums `totalIdleSecs` from server (closed sessions only) + local live counter to avoid double-counting

### 10.2 Late Detection

```
Employee clicks "Start Shift" → POST /api/time/start
  │
  ├─ Read maxClockInTime from OrgSettings (e.g., "09:00")
  ├─ Compare current HH:MM against limit
  └─ isLate = (currentMinutesSinceMidnight > limitMinutesSinceMidnight)
```

### 10.3 Break Management

- **Toggle pattern**: Single endpoint `POST /api/time/break` — starts or ends break
- **Hard limit**: Maximum 10 breaks per calendar day per user
- **Auto-close on stop**: `POST /api/time/stop` closes any open break before ending shift
- **Screen lock auto-break**: Desktop sends `screen-locked` IPC → renderer triggers break start

### 10.4 App Usage Delta Sync

- **Sync frequency**: Every 5 seconds (near-real-time)
- **Delta capping**: Max 3600s per delta to prevent session-restart inflation
- **Name normalization**: URLs reduced to `hostname[:port]`, desktop apps cleaned of version/trademark chars
- **Foreground-only timing**: Only the active window accrues seconds; background apps tracked for presence
- **Process exclusion**: 30+ Windows system processes filtered out (svchost, dwm, csrss, etc.)

---

## 11. Non-Functional Requirements

| Requirement | Current State | Assessment |
|-------------|--------------|------------|
| **Availability** | Single-server SQLite, no replication | ⚠️ Single point of failure |
| **Scalability** | SQLite file-lock limits to ~50 concurrent writers | ⚠️ Limited to small teams |
| **Latency** | Local SQLite: <5ms queries. OneDrive upload: 1-5s | ✅ Good for primary ops |
| **Durability** | SQLite file on disk + OneDrive for screenshots | ✅ Adequate for scale |
| **Security** | JWT (HS256), bcrypt (cost 10), CORS open (`*`) | ⚠️ CORS needs restriction |
| **Compliance** | Screenshots stored in org OneDrive (GDPR-relevant) | ⚠️ Needs consent framework |

---

## 12. Rate Limiting & Throttling

> [!CAUTION]
> **No rate limiting is currently implemented.** The system has NO middleware for request throttling.

| Concern | Current Mitigation | Risk |
|---------|-------------------|------|
| API abuse | None | HIGH — unauthenticated endpoints (`/login`, `/register`) vulnerable to brute-force |
| Usage sync flooding | 5s client-side interval | MEDIUM — malicious client could sync faster |
| Screenshot upload | 10min client-side interval + 20MB payload limit | LOW — authenticated + size-capped |
| Break spam | 10 breaks/day hard limit | ✅ Enforced server-side |
| SSE connections | One SSE per userId (Map overwrite) | ✅ Self-limiting |

---

## 13. Architectural Trade-offs

| Decision | Trade-off | Rationale |
|----------|-----------|-----------|
| **SQLite over PostgreSQL** | No concurrent writes, no horizontal scaling | Simple deployment, zero-config, file-portable |
| **In-memory device session store** | Lost on restart (5min TTL mitigates) | Simplicity; device-flow is single-use |
| **In-memory SSE registry** | Lost on restart; single-process only | Adequate for single-server deployment |
| **PowerShell for app tracking** | Windows-only; 12s timeout per poll | Full access to Win32 APIs without native modules |
| **OneDrive for screenshots** | Vendor lock-in to Microsoft 365 | Already part of org's M365 suite; no self-hosted storage needed |
| **Admin creds in .env** | Single admin account, no admin user management | Fast bootstrap; adequate for single-admin orgs |
| **25MB JSON body limit** | Memory pressure on large screenshots | Needed for base64-encoded PNG screenshots |
| **No queue for uploads** | Upload failure blocks response; no retry | Simplified architecture; failure recorded in DB |
| **Delete + re-insert for usage sync** | Brief window with no data during sync | Atomic-enough for SQLite; prevents stale ghost rows |

---

## 14. Limitations

| # | Limitation | Impact |
|---|-----------|--------|
| 1 | **Windows-only desktop agent** | PowerShell + Win32 APIs prevent macOS/Linux support |
| 2 | **Single admin account** | No multi-admin, no admin roles/permissions |
| 3 | **No offline desktop support** | If backend is unreachable, shifts/idle/usage are lost |
| 4 | **No data export** | No CSV/PDF export for attendance or usage reports |
| 5 | **No notification system** | No email/Slack alerts for late arrivals or anomalies |
| 6 | **SQLite write contention** | >50 concurrent users will hit file-lock bottleneck |
| 7 | **No audit log** | Admin actions (user edits, deletions) are not logged |
| 8 | **CORS wildcard** | `cors()` with no origin restriction — accepts all origins |
| 9 | **No HTTPS** | All traffic over plain HTTP (localhost-only assumed) |
| 10 | **No screenshot deletion** | OneDrive files accumulate indefinitely |

---

## 15. Advantages

| # | Advantage | Detail |
|---|-----------|--------|
| 1 | **Real-time push architecture** | SSE eliminates polling for config changes — instant threshold updates |
| 2 | **Zero-infrastructure database** | SQLite requires no server setup, migrations via Prisma |
| 3 | **Device-flow auth** | Secure browser-delegated login — desktop never handles passwords |
| 4 | **Deep app intelligence** | Win32 `EnumWindows` + `UIAutomation` captures actual browser URLs, not just "Chrome" |
| 5 | **Smart name normalization** | Dedupes `Google Chrome` vs `chrome.exe` vs URL hostnames automatically |
| 6 | **Delta-based usage aggregation** | Prevents session-restart inflation with 3600s cap and negative-delta handling |
| 7 | **Screenshot pipeline** | PNG capture → WebP compression (sharp) → OneDrive storage with full metadata audit trail |
| 8 | **Configurable policies** | Expected work hours, active hours, max breaks, clock-in deadline — all admin-adjustable |
| 9 | **Per-user idle thresholds** | Admins can customize idle sensitivity per employee with instant push |
| 10 | **Swagger API docs** | Interactive API documentation with persistent Quick-Auth token bar |

---

## 16. Future Suggestions

### 16.1 Critical Path (Recommended Next)

| Priority | Suggestion | Effort |
|----------|-----------|--------|
| 🔴 P0 | **Add rate limiting** (`express-rate-limit`) on auth endpoints | 1 day |
| 🔴 P0 | **Restrict CORS origins** to known frontend URLs | 1 hour |
| 🔴 P0 | **HTTPS/TLS** for production deployment | 1 day |
| 🟡 P1 | **Migrate SQLite → PostgreSQL** for concurrent writes and scalability | 3 days |
| 🟡 P1 | **Add audit logging** for admin actions | 2 days |
| 🟡 P1 | **Offline queue** in desktop agent (SQLite buffer when backend unreachable) | 3 days |

### 16.2 Feature Enhancements

| Suggestion | Description |
|-----------|-------------|
| **Multi-admin support** | Admin user table with roles (Super Admin, Manager, Viewer) |
| **macOS/Linux agent** | Replace PowerShell tracker with cross-platform module (e.g., `active-win`) |
| **Report generation** | PDF/CSV export for attendance, productivity, and app usage reports |
| **Email notifications** | Alert admin on late arrivals, no-shows, or extended idle periods |
| **Employee self-service portal** | Let employees view their own shift history and productivity stats |
| **Screenshot auto-purge** | Retention policy to auto-delete screenshots older than N days |
| **Webhook integrations** | Push events to Slack, Teams, or custom webhooks |
| **Geofencing** | Location-based clock-in validation for hybrid work |
| **Mobile companion app** | React Native app for field employees |
| **AI-powered insights** | LLM-based summarization of productivity patterns and anomaly detection |

### 16.3 Architecture Evolution Path

```
Current State                          Future State
─────────────                          ────────────
SQLite (single file)          ───►     PostgreSQL (managed)
Single Express server         ───►     Docker + Kubernetes pods
In-memory SSE registry        ───►     Redis Pub/Sub for SSE
OneDrive only                 ───►     Pluggable storage (S3, GCS, OneDrive)
Monolith backend              ───►     Service mesh (auth, tracking, screenshots)
No caching                    ───►     Redis cache for hot dashboard queries
No queue                      ───►     Bull/BullMQ for screenshot processing
PowerShell-only tracking      ───►     Cross-platform native modules
```

---

> *This document was generated through exhaustive static analysis of the Yo HRMX codebase across all three repositories: [Time-Tracking-backend](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-backend), [Time-Tracking-Desktop](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-Desktop), and [Time-Tracking-website](file:///c:/Users/YoForexTech/Desktop/Software/Time-Tracking-website).*
