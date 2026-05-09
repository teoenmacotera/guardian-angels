# Guardian Angels — Project Guide

## What This App Does

Guardian Angels is a **collective protection mobile app** that connects people in real time during emergencies. Core premise: safety through community.

### Key Features

| Feature | Description |
|---|---|
| **SOS Button** | One-tap panic button that broadcasts an emergency alert to all nearby users within a configurable radius |
| **Nearby Alerts** | Real-time feed of active emergencies in the user's vicinity, sorted by proximity |
| **Safe Route Maps** | Community-sourced map overlays marking safe/unsafe zones and recommended routes |
| **Reputation System** | Points and badges awarded for responding to SOS alerts, verifying incidents, and helping others |
| **Guardian Network** | Users can designate trusted contacts who receive priority notifications when SOS is triggered |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Expo SDK (React Native) |
| Language | JavaScript (JSX) |
| Navigation | React Navigation v7 (Stack + Bottom Tabs) |
| Backend / DB | Supabase (Postgres + Realtime + Auth + Storage) |
| Location | expo-location |
| Push Notifications | expo-notifications |
| Maps | react-native-maps (via Expo) |
| State | React Context + hooks (no Redux) |
| Styling | StyleSheet (no styled-components) |

---

## Project Structure

```
guardian-angels/
├── src/
│   ├── screens/          # One file per screen, named <ScreenName>Screen.jsx
│   │   ├── HomeScreen.jsx
│   │   ├── SOSScreen.jsx
│   │   ├── MapScreen.jsx
│   │   ├── AlertsScreen.jsx
│   │   ├── ProfileScreen.jsx
│   │   ├── ReputationScreen.jsx
│   │   ├── AuthScreen.jsx
│   │   └── index.js
│   ├── components/       # Reusable UI components
│   │   ├── SOSButton.jsx        # Large panic button, handles hold-to-confirm
│   │   ├── AlertCard.jsx        # Card shown in alerts feed
│   │   ├── UserMarker.jsx       # Map marker for nearby users
│   │   ├── ReputationBadge.jsx  # Displays user reputation tier
│   │   ├── SafeRouteOverlay.jsx # Map overlay for safe routes
│   │   ├── EmergencyModal.jsx   # Fullscreen SOS confirmation modal
│   │   └── index.js
│   ├── navigation/       # Navigator definitions only — no business logic
│   │   ├── RootNavigator.jsx    # Auth gate: routes to Auth or Main
│   │   ├── MainTabs.jsx         # Bottom tab bar (Home, Map, Alerts, Profile)
│   │   ├── AuthNavigator.jsx    # Login / Register stack
│   │   └── index.js
│   ├── services/         # All external API calls go here
│   │   ├── supabase.js          # Supabase client singleton
│   │   ├── locationService.js   # expo-location wrappers
│   │   ├── notificationService.js # expo-notifications setup & sending
│   │   ├── alertService.js      # CRUD for SOS alerts in Supabase
│   │   ├── reputationService.js # Reputation point calculations & updates
│   │   └── index.js
│   ├── hooks/            # Custom React hooks — one concern per hook
│   │   ├── useLocation.js       # Tracks user GPS position
│   │   ├── useAlerts.js         # Subscribes to nearby alerts via Supabase Realtime
│   │   ├── useNotifications.js  # Push token registration & foreground handler
│   │   ├── useReputation.js     # Fetches and updates reputation score
│   │   ├── useAuth.js           # Auth state (session, user, signIn, signOut)
│   │   ├── useNearbyUsers.js    # Live list of users within radius
│   │   └── index.js
│   ├── utils/            # Pure functions, no side effects
│   │   ├── geo.js               # calculateDistance (Haversine), formatDistance
│   │   ├── time.js              # formatTimestamp, timeAgo
│   │   ├── alerts.js            # Severity color mapping, labels
│   │   ├── validators.js        # Phone/email validation
│   │   └── index.js
│   └── assets/           # App-specific static assets (icons, sounds, fonts)
├── assets/               # Expo default assets (icon.png, splash-icon.png)
├── app.json              # Expo config — app name: "Guardian Angels"
├── App.js                # Entry point — mounts RootNavigator
├── CLAUDE.md             # This file
└── package.json
```

---

## Supabase Schema (planned)

### `profiles`
| Column | Type | Notes |
|---|---|---|
| id | uuid | FK → auth.users |
| username | text | |
| phone | text | |
| reputation_points | int | default 0 |
| reputation_tier | text | 'bronze' \| 'silver' \| 'gold' \| 'guardian' |
| guardian_network | uuid[] | Array of trusted contact IDs |
| last_location | geography | PostGIS point |
| updated_at | timestamptz | |

### `alerts`
| Column | Type | Notes |
|---|---|---|
| id | uuid | |
| user_id | uuid | FK → profiles |
| type | text | 'sos' \| 'warning' \| 'info' |
| severity | text | 'critical' \| 'high' \| 'medium' \| 'low' |
| location | geography | PostGIS point |
| description | text | Optional user note |
| active | bool | False once resolved |
| responders | uuid[] | Users who responded |
| created_at | timestamptz | |

### `reputation_events`
| Column | Type | Notes |
|---|---|---|
| id | uuid | |
| user_id | uuid | Recipient |
| event_type | text | 'sos_response' \| 'incident_verify' \| 'safe_route_add' |
| points | int | |
| reference_id | uuid | FK to alert or route that triggered it |
| created_at | timestamptz | |

---

## Reputation Tiers

| Tier | Points | Perks |
|---|---|---|
| Bronze | 0–99 | Basic access |
| Silver | 100–499 | Alert priority boost |
| Gold | 500–999 | Guardian badge, extended alert radius |
| Guardian | 1000+ | Community moderator tools, verified label |

### Point Events
- Respond to SOS alert: **+15 pts**
- Verify reported incident: **+5 pts**
- Add/validate safe route: **+10 pts**
- Receive positive rating from helped user: **+20 pts**

---

## Key Conventions

- **No Redux.** State is React Context + custom hooks. Keep contexts thin.
- **Services are the only place that imports `supabase`** — screens and hooks call services, never Supabase directly.
- **Hooks handle subscriptions.** Supabase Realtime channels are set up in hooks, cleaned up in the `useEffect` return.
- **All distance calculations use Haversine** via `utils/geo.js`. Never compute distance inline.
- **SOS flow:** `SOSButton` (hold 3s) → `EmergencyModal` (confirm) → `alertService.createAlert()` → Supabase insert → Realtime broadcast → `notificationService.sendToNearby()`.
- **Location privacy:** exact coordinates are only stored while an alert is active. Idle users share ±500m fuzzed location.
- File naming: screens = `PascalCase.jsx`, hooks = `camelCase.js`, utils = `camelCase.js`.

---

## Environment Variables

Create a `.env` file at project root (never commit it):

```
EXPO_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
EXPO_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

Access in code via `process.env.EXPO_PUBLIC_SUPABASE_URL`.

---

## Running the Project

```bash
npm start          # Expo dev server
npm run android    # Android emulator / device
npm run ios        # iOS simulator (macOS only)
npm run web        # Browser
```

Use the **Expo Go** app on a physical device to scan the QR code during development.

---

## Current Status

- [x] Expo blank template initialized
- [x] Folder structure created
- [x] Dependencies installed (react-navigation, expo-location, expo-notifications, supabase)
- [ ] Supabase project created & schema applied
- [ ] Auth flow (login/register screens)
- [ ] SOS button MVP
- [ ] Real-time alerts feed
- [ ] Map with nearby users
- [ ] Reputation system
