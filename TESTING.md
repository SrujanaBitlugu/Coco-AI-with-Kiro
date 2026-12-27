# Testing and Verification

Full results with dates are in [../PROJECT_LOG.md](../PROJECT_LOG.md),
section 5. This page lists what was checked and how to repeat the checks.

## Quick checks (main app on port 5000)

```bash
# Build the frontend
npm run build

# Server health: ok:true and service flags
curl -s http://localhost:5000/api/health

# Demo login and a few pages
curl -s -c /tmp/c.jar -H 'Content-Type: application/json' \
  -d '{"email":"demo@coco.study","password":"CocoDemo123!"}' \
  http://localhost:5000/api/auth/login > /dev/null
curl -s -b /tmp/c.jar http://localhost:5000/api/dashboard | head -c 200
```

Service flags on a key-less setup should be:
`meetingBot:false, ai:false, localTranscription:true, gmail:false, whatsapp:false`.

## What was verified (summary)

| Area | Result |
| --- | --- |
| `npm run build` | Passes |
| Demo login, dashboard, meetings, tasks, notes, planner, study, notifications, integrations, opportunities, analytics, security, career lists, search | HTTP 200 |
| Built-in Kiro chat | Correct answer (`12*12+5` → 149), builtin mode |
| Recording upload (sample WAV, temp DB) | 202 → processing → completed with transcript + report (~12 s) |
| Bad file type upload (`.txt`) | Rejected with clear message |
| Calendar feed (.ics) without keys | 200, valid iCalendar |
| Attendee invite with fake key | Reached Attendee; "Invalid or disabled API key" |
| Attendee invite without consent | 400 consent message |
| AI mode with local mock provider | `mode:"ai"`, Bearer header + model sent, reply used |
| AI provider unreachable | Built-in answer with notice |
| Gmail OAuth with fake keys | Reached Google; "OAuth client was not found" |
| WhatsApp with fake keys | Webhook verify OK; send reached Meta, 502 invalid token; inbound simulated message created notification |
| Integrations page colors | Yellow warning class removed; build passes (not re-viewed by eye) |
| Meeting form typing focus (headless Chrome) | Focus stays in the title input after typing; modal does not close or shift focus |
| Sidebar navigation (headless Chrome) | All 25 links open their own page |
| Dashboard stat cards (headless Chrome) | 3 cards open `/meetings`, `/knowledge`, `/action-items` |
| Search quick actions (headless Chrome) | 6 links open their own pages (`/meetings`, `/tasks`, `/study`, `/action-items`, `/career`) |
| Browser console during navigation test | No errors |

## Not verified (needs you or your accounts)

- Gmail sign-in, read and send with a real Google account.
- WhatsApp send and incoming webhook with a real Meta app (needs public HTTPS).
- Kiro joining a real Zoom / Google Meet / Teams meeting with a real Attendee key.
- AI provider with a real key.
- Microphone, spoken replies, browser notifications, browser recording capture.
- Dashboard and Integrations page visual look after the latest edits.
- Weekend Zoom class schedule (needs start time and time zone).

## Tests with fake keys

When testing connectors with fake keys or mock servers, always use a copied
database and a temporary port (for example `PORT=5056 DATABASE_PATH=...`), so
the demo database stays clean. Delete the temporary files and stop the
temporary server afterwards.
