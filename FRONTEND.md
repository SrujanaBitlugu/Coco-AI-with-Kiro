# Frontend

Location: `client/`
Stack: React 19, Vite 7, React Router 7, lucide-react icons, recharts charts.
Styles: one global stylesheet `client/src/styles.css` plus theme variables,
with a light theme selected through `html[data-theme="light"]`.
Build output: `client/dist/` (served by the Express server).
Config: `client/vite.config.js` (dev proxy to the API on port 5000).

## Entry points

- `client/index.html` — HTML shell.
- `client/src/main.jsx` — mounts React, wraps providers and the router.
- `client/src/App.jsx` — route table and guards:
  - Public: `/welcome`, `/login`, `/register`, `/forgot-password`, `/reset-password`.
  - Onboarding: `/onboarding`.
  - Signed-in workspace (inside `WorkspaceLayout` + `AppShell`):
    `/`, `/meetings`, `/meetings/:id`, `/planner`, `/tasks`, `/action-items`,
    `/knowledge`, `/study`, `/analytics`, `/career`, `/opportunities`,
    `/academics`, `/reminders`, `/integrations`, `/notifications`,
    `/security`, `/settings`, `/admin`.
  - Anything else: `NotFoundPage`.

## Layout

`client/src/layout/AppShell.jsx` holds the main frame:
- Left sidebar: brand, "New meeting" button, grouped navigation, smart lists
  (Today / Upcoming / Done), My subjects, profile menu.
- Center: top bar (mobile menu, search, notifications bell, theme toggle,
  avatar) and the active page through `<Outlet>`.
- Right: `AssistantPanel` (Kiro chat) with a mobile floating "Ask Kiro" button;
  the same chat can open in a full-screen modal.
- Global search dialog (`Ctrl K` / top bar button): searches meetings, tasks,
  subjects, notes and opportunities; quick links at the top.
- Reminder poller: every 15 seconds it checks due reminders, shows a toast and
  a browser notification when allowed.
- `MeetingForm` modal is mounted here so "New meeting" works on every page.

## Contexts and shared state

- `AuthContext` — user, login/logout, theme toggle.
- `WorkspaceContext` — dashboard data, subjects, reminders, refresh.
- `NotificationsContext` — unread count and list refresh.
- `ChatContext` — chat open state, mode/status, history.
- `ToastContext` — small success/error/info toasts.
- `BrandingContext` — the uploaded Coco image URL.

## Pages (`client/src/pages/`)

| Page | Route | Purpose |
| --- | --- | --- |
| `LandingPage` | `/welcome` | Public home with features and sign-in links |
| `AuthPage` | `/login`, `/register`, `/forgot-password`, `/reset-password` | Auth forms |
| `OnboardingPage` | `/onboarding` | First-run name, goals, preferences |
| `DashboardPage` | `/` | Greeting, stat cards, meetings timeline, top tasks, today blocks, recent reports |
| `MeetingsPage` | `/meetings` | List, tabs, search, create/edit, open, delete, bot refresh |
| `MeetingDetailPage` | `/meetings/:id` | Upload / browser capture, transcript, report, action items, quiz, study, ask-Kiro, bot controls, exports |
| `PlannerPage` | `/planner` | Week planner blocks and auto-plan |
| `TasksPage` | `/tasks` | Tasks list with smart filters and quick add |
| `ActionItemsPage` | `/action-items` | Action items from meetings; sync to Tasks |
| `KnowledgePage` | `/knowledge` | Transcript snippet search and topics |
| `StudyPage` | `/study` | Flashcard decks, quizzes, mastery |
| `AnalyticsPage` | `/analytics` | Study and meeting metrics |
| `CareerPage` | `/career` | Resume versions and review, applications |
| `OpportunitiesPage` | `/opportunities` | Hackathons and programs |
| `AcademicsPage` | `/academics` | Subjects |
| `RemindersPage` | `/reminders` | Reminders list |
| `IntegrationsPage` | `/integrations` | Plugin cards, keys status, Connect Gmail, Send test, toggles |
| `NotificationsPage` | `/notifications` | Notifications with Open buttons |
| `SecurityPage` | `/security` | Audit log, export, delete account |
| `SettingsPage` | `/settings` | Profile, phone, alert preferences, Coco image, password |
| `AdminPage` | `/admin` | Admin overview (admin users only) |
| `NotFoundPage` | `*` | 404 page |

## Shared components (`client/src/components/`)

- `Modal.jsx` — shared dialog (portal, Escape to close, backdrop click, focus).
  Fixed 2026-12-27: the focus effect now runs only when `open` changes and
  stores `onClose` in a ref. Before, every keystroke in a form re-ran the
  effect and moved focus to the X (close) button. It also now focuses
  `[data-autofocus]` or the first field inside the modal body.
- `MeetingForm.jsx` — new/edit meeting form (title, date/time, duration,
  repeat, reminder, link, platform, capture mode, consent checkboxes, bot
  invite).
- `TaskForm.jsx`, `NoteForm.jsx`, `SubjectForm.jsx`, `BlockForm.jsx`,
  `ReminderForm.jsx`, `OpportunityForm.jsx` — other create/edit forms.
- `Assistant.jsx` — Kiro chat UI, suggestion chips, Confirm/Cancel cards.
- `CocoMark.jsx` — Coco image (uploaded image or default mascot).
- `EmptyState.jsx` — empty and loading states.
- `RichText.jsx` — safe formatted text renderer.

## Client libraries (`client/src/lib/`)

- `api.js` — fetch wrapper for `/api`, cookie credentials, JSON errors.
- `format.js` — dates, times, greeting, time-ago, local datetime helpers.
- `meetings.js` — labels and status classes for meetings.
- `brand.js` — app name and assistant name constants.

## Notes

- The uploaded Coco image is shown exactly as uploaded (stored via
  `POST /api/branding/coco`).
- The Integrations page has no yellow warning styles; unavailable plugins show
  a grey "Needs server key" tag, a muted note, and a disabled button.
- Navigation check (2026-12-27, headless Chrome): all 25 sidebar links, 3
  dashboard stat cards and 6 search quick links opened their own pages.
