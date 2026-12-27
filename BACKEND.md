# Backend

Location: `server/`
Stack: Node.js 20+, Express 4, better-sqlite3, Multer, pdfkit, docx,
jsonwebtoken, bcryptjs, express-rate-limit, dotenv.
Transcription: Python 3 + faster-whisper through `server/python/transcribe.py`.

## Entry and core files

- `server/index.js` — starts the server on `PORT` (default 5000), prints the
  mode (built-in or AI), seeds the demo account when allowed.
- `server/app.js` — Express app: security headers, JSON parsing, cookies,
  same-origin guard, static `client/dist`, API routers, health endpoint,
  error handler, SPA fallback to `index.html`.
- `server/config.js` — reads `.env`: port, database path, uploads dir, JWT
  secret, demo seed switch, bot/Attendee, whisper, email, AI, Gmail, WhatsApp.
- `server/db.js` — opens the SQLite database, applies `server/schema.sql`.
- `server/auth.js` — JWT cookie create/verify, `requireAuth` middleware,
  optional admin check.
- `server/http.js` — `wrap` async error helper and `HttpError`.
- `server/utils.js` — id parsing, string cleanup, date helpers, LIKE escaping.
- `server/seed.js` — demo user, sample meeting, sample transcript/report,
  tasks, subjects, notes (all sample data is labelled in the UI).

## Layers

`server/routes/*.js` = HTTP input/output and permission checks.
`server/services/*.js` = logic shared by routes, jobs and chat actions.

### Route modules and base paths

Mounted in `server/app.js` under `/api`:

| Base path | Route file | Main job |
| --- | --- | --- |
| `/api/branding` | `branding.js` | Upload/serve the Coco image |
| `/api/calendar` | `calendar.js` | Public `.ics` feed by token |
| `/api/auth` | `auth.js` | Register, login, logout, profile, password |
| `/api/dashboard` | `dashboard.js` | Dashboard summary data |
| `/api/meetings` | `meetings.js` | Meeting CRUD, exports, bot join/refresh, retry/regenerate, transcript, ask, quiz attempts, study progress |
| `/api/recordings` | `recordings.js` | Upload, list, file download, retry, delete |
| `/api/action-items` | `actionItems.js` | List/create/update/delete, sync to a task |
| `/api/knowledge` | `knowledge.js` | Insight search and suggestions |
| `/api/study` | `study.js` | Study sets, cards, quizzes |
| `/api/analytics` | `analytics.js` | Study and meeting metrics |
| `/api/notifications` | `notifications.js` | List, mark read, clear read |
| `/api/integrations` | `integrations.js` | Plugin catalog, toggles, Gmail OAuth connect/callback, WhatsApp test, webhook test |
| `/api/gmail` | `gmail.js` | Status, messages, send (Confirm required) |
| `/api/whatsapp` | `whatsapp.js` | Webhook verify/receive, send (Confirm required) |
| `/api/security` | `security.js` | Audit log, data export, delete account |
| `/api/admin` | `admin.js` | Admin overview |
| `/api/career` | `career.js` | Resumes, review, applications |
| `/api/tasks` | `tasks.js` | Tasks CRUD |
| `/api/subjects` | `subjects.js` | Subjects CRUD |
| `/api/planner` | `planner.js` | Blocks, auto-plan |
| `/api/reminders` | `reminders.js` | Reminders, due list, mark notified |
| `/api/notes` | `notes.js` | Notes CRUD |
| `/api/opportunities` | `opportunities.js` | Devpost + curated, custom, save |
| `/api/search` | `search.js` | Global search |
| `/api/chat` | `chat.js` | Kiro chat, history, confirm/cancel actions |
| `/api/health` | `app.js` | App and service flags |
| `/api` (unknown) | `app.js` | JSON 404 |

## Services (`server/services/`)

- `processor.js` — recording pipeline: queue, call local Whisper, build
  transcript, run report engine, update meeting status, reminders,
  notifications, bot polling (`pollActiveBots`), bot launch/sync/cancel.
  Bot gates: link present, meeting scheduled, consent confirmed, plugin
  allowed, `ATTENDEE_API_KEY` set. Waiting rooms are never bypassed.
- `attendee.js` — Attendee API calls (create/get/delete bot, get transcript,
  transcript mapping). API base from `ATTENDEE_API_BASE`.
- `reportEngine.js` — built-in extractive report, topics, notes, action items,
  flashcards, quiz.
- `ai.js` / `llm.js` — AI status and OpenAI-compatible chat completion call;
  built-in fallback when no key or provider unreachable.
- `builtinTutor.js` — offline Kiro answers (maths, explanations, workspace help).
- `actions.js` — Kiro actions that change data; each needs Confirm.
- `meetingQA.js` — transcript-only Q&A with timestamp citations.
- `gmail.js` — OAuth URL, token exchange/refresh, message list/read/send.
- `whatsapp.js` — Meta Cloud API send, webhook parse.
- `governance.js` — plugin catalog, enabled checks, audit log, notifications.
- `meetings.js` — meeting queries, recurring next occurrence, detail builder.
- `tasks.js`, `planning.js`, `dateParser.js`, `opportunities.js`,
  `exportService.js` — helpers for tasks, planner, dates, Devpost fetch,
  JSON/PDF/DOCX/Markdown exports.

## Database (`data/coco.db`)

Schema file: `server/schema.sql`. Tables:
`users`, `user_settings`, `subjects`, `tasks`, `schedule_blocks`, `reminders`,
`opportunities`, `saved_opportunities`, `notes`, `chat_messages`,
`password_resets`, `meetings`, `participants`, `recordings`, `transcripts`,
`transcript_segments`, `meeting_reports`, `action_items`, `meeting_questions`,
`quiz_attempts`, `study_progress`, `notifications`, `audit_logs`,
`integrations`, `pending_actions`, `resumes`, `job_applications`.

Data isolation: each row is tied to `user_id`; every query filters by the
signed-in user. SQLite files and WAL files are git-ignored.

## Auth and security

- Passwords hashed with bcrypt.
- Session is a signed HttpOnly cookie (JWT).
- Login and password reset are rate-limited.
- Same-origin guard on `/api`.
- Recording consent and transcription consent are required before upload or
  bot join.
- Secrets stay in `.env`; the server never prints key values.
- `GET /api/health` returns flags: `meetingBot`, `ai`, `localTranscription`,
  `gmail`, `whatsapp`.

## Environment (`.env`)

See `.env.example` for all names. Key groups:
- Always: `JWT_SECRET` (set a long random value), optional `PORT`, `DATABASE_PATH`.
- Bot: `ATTENDEE_API_KEY`, `ATTENDEE_API_BASE`, `COCO_BOT_NAME`, `BOT_POLL_SECONDS`.
- Transcription: `WHISPER_MODEL`, `PYTHON_PATH`.
- AI: `ARK_API_KEY` or `AI_API_KEY`, `AI_BASE_URL`, `AI_MODEL`.
- Email: `RESEND_API_KEY`, `EMAIL_FROM`, `APP_URL`.
- Gmail: `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `GOOGLE_REDIRECT_URI`.
- WhatsApp: `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_PHONE_NUMBER_ID`,
  `WHATSAPP_VERIFY_TOKEN`, `WHATSAPP_API_VERSION`.
