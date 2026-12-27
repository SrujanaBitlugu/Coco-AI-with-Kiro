# API Reference

Base URL: `http://localhost:5000`
All paths below are under `/api` unless marked public.
Auth: signed HttpOnly cookie from `POST /api/auth/login`.
State-changing calls that touch outside apps ask for `confirm: true`.

Errors are JSON: `{ "error": "message" }` with the matching HTTP status.

## Health

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/health` | Public. Returns `ok` and service flags |

## Auth — `/api/auth`

| Method | Path | Notes |
| --- | --- | --- |
| POST | `/register` | Public. Create account |
| POST | `/login` | Public. Sets session cookie |
| POST | `/logout` | Clears cookie |
| GET | `/me` | Current user |
| PATCH | `/profile` | Name, phone, preferences |
| POST | `/onboarding` | Complete onboarding |
| POST | `/change-password` | Needs current password |
| POST | `/forgot-password` | Public. Email link or on-screen link |
| POST | `/reset-password` | Public. With reset token/code |

## Meetings — `/api/meetings`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/` | List; query `filter`, `search` |
| POST | `/` | Create. Consent required; recurring supported |
| GET | `/:id` | Detail: meeting, recording, transcript, report, action items, quiz, study |
| PATCH | `/:id` | Update |
| DELETE | `/:id` | Delete |
| GET | `/:id/export` | JSON/PDF/DOCX/Markdown export (`format`) |
| POST | `/:id/bot/join` | Invite Kiro (needs consent, plugin, Attendee key) |
| POST | `/:id/bot/refresh` | Poll bot status/transcript |
| POST | `/:id/retry` | Retry failed processing |
| POST | `/:id/regenerate` | Regenerate report |
| PUT | `/:id/transcript` | Save edited transcript |
| POST | `/:id/ask` | Ask Kiro from this meeting only |
| POST | `/:id/quiz-attempts` | Save quiz attempt |
| POST | `/:id/study-progress` | Update mastery |

## Recordings — `/api/recordings`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/` | List recordings |
| POST | `/upload` | `multipart/form-data`: `meetingId`, `file`, optional `language`, `source` (`upload` or `live`). Allowed: mp3, wav, m4a, mp4, webm, ogg, oga, aac, mov, flac. Max 200 MB. Returns 202 and starts local processing |
| GET | `/:id/file` | Download/open stored file |
| POST | `/:id/retry` | Retry processing |
| DELETE | `/:id` | Delete recording |

## Action items — `/api/action-items`

| Method | Path |
| --- | --- |
| GET | `/` |
| POST | `/` |
| PATCH | `/:id` |
| POST | `/:id/sync-task` |
| DELETE | `/:id` |

## Tasks — `/api/tasks`

| Method | Path |
| --- | --- |
| GET | `/` (supports filters) |
| GET | `/:id` |
| POST | `/` |
| PATCH | `/:id` |
| DELETE | `/:id` |

## Subjects — `/api/subjects`

| Method | Path |
| --- | --- |
| GET | `/` |
| POST | `/` |
| PATCH | `/:id` |
| DELETE | `/:id` |

## Planner — `/api/planner`

| Method | Path |
| --- | --- |
| GET | `/` |
| POST | `/` |
| POST | `/auto-plan` |
| PATCH | `/:id` |
| DELETE | `/:id` |

## Reminders — `/api/reminders`

| Method | Path |
| --- | --- |
| GET | `/` |
| GET | `/due` |
| POST | `/` |
| PATCH | `/:id` |
| POST | `/:id/notified` |
| DELETE | `/:id` |

## Notes — `/api/notes`

| Method | Path |
| --- | --- |
| GET | `/` |
| POST | `/` |
| PATCH | `/:id` |
| DELETE | `/:id` |

## Dashboard and analytics

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/dashboard` | Stats, upcoming/today/recent meetings, top tasks, today blocks |
| GET | `/api/analytics` | Study and meeting metrics |

## Knowledge and study

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/api/knowledge` | Search insights (`q`) |
| GET | `/api/knowledge/suggest` | Suggestions |
| GET | `/api/study` | All study sets |
| GET | `/api/study/:meetingId` | One set |

## Chat — `/api/chat`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/status` | Mode (`builtin` or `ai`) and label |
| GET | `/history` | Chat messages |
| POST | `/` | Send `{ message }`. Returns reply; may return a pending action card |
| POST | `/actions/:id/confirm` | Apply a pending action |
| POST | `/actions/:id/cancel` | Cancel a pending action |
| DELETE | `/history` | Clear chat history |

## Notifications — `/api/notifications`

| Method | Path |
| --- | --- |
| GET | `/` |
| POST | `/read-all` |
| POST | `/:id/read` |
| DELETE | `/read` |

## Integrations — `/api/integrations`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/` | Catalog with `available`, `enabled`, `envKey`, `setupHint`, scopes |
| GET | `/gmail/connect` | Returns Google OAuth URL (needs Gmail keys) |
| GET | `/gmail/callback` | Public OAuth callback from Google |
| PATCH | `/:provider` | Enable/disable a plugin; `confirm: true` |
| POST | `/whatsapp/test` | Send test message (needs WhatsApp keys) |
| POST | `/webhook/test` | Send webhook test |

## Gmail — `/api/gmail`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/status` | Connected account and readiness |
| GET | `/messages` | List selected messages |
| GET | `/messages/:id` | Read one message |
| POST | `/send` | Send mail; needs `confirm: true` |

## WhatsApp — `/api/whatsapp`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/webhook` | Public Meta verification (verify token) |
| POST | `/webhook` | Public inbound message handler |
| POST | `/send` | Send message; needs `confirm: true` |

## Career — `/api/career`

| Method | Path |
| --- | --- |
| GET | `/resumes` |
| GET | `/resumes/:id` |
| POST | `/resumes` |
| PATCH | `/resumes/:id` |
| DELETE | `/resumes/:id` |
| GET | `/applications` |
| POST | `/applications` |
| PATCH | `/applications/:id` |
| DELETE | `/applications/:id` |

## Opportunities — `/api/opportunities`

| Method | Path |
| --- | --- |
| GET | `/` (query `q`) |
| POST | `/custom` |
| DELETE | `/custom/:id` |
| POST | `/:id/save` |

## Search — `/api/search`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/?q=...` | Meetings, tasks, subjects, notes, opportunities (min 2 chars) |

## Security — `/api/security`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/audit` | Audit log |
| GET | `/export` | Download all user data as JSON |
| DELETE | `/account` | Delete account (not allowed for demo) |

## Admin — `/api/admin`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/overview` | Admin only |

## Branding — `/api/branding`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/coco/info` | Public. Has image, version, type |
| GET | `/coco` | Public. Image bytes |
| POST | `/coco` | Signed-in. Upload JPG/PNG/WebP up to 6 MB |

## Calendar feed — `/api/calendar`

| Method | Path | Notes |
| --- | --- | --- |
| GET | `/feed/:file` | Public with private token. Returns `.ics` calendar |

## Static app

`GET /` and every non-`/api` path return the built SPA (`client/dist/index.html`).
