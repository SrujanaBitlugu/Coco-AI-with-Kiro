# Project File Index

Root: `C:\Users\Dell\COCO-AI`

```
COCO-AI/
├─ package.json                 scripts, dependencies (Node >= 20.19)
├─ package-lock.json
├─ README.md                    project overview, quick start, env table
├─ PROJECT_LOG.md               end-to-end work record and test results
├─ .env                         your local keys (empty; git-ignored)
├─ .env.example                 documented template for .env
├─ .gitignore                   ignores node_modules, .env, database, uploads, dist
├─ docs/
│  ├─ README.md                 docs index
│  ├─ FRONTEND.md               client structure and pages
│  ├─ BACKEND.md                server structure, services, database
│  ├─ API.md                    all HTTP endpoints
│  ├─ INDEX.md                  this file index
│  ├─ GIT.md                    git / GitHub readiness
│  ├─ KEY_SETUP.md              how to get each key and connect apps
│  └─ TESTING.md                checks done and how to repeat them
├─ scripts/
│  └─ make-test-audio.ps1       makes a small test audio file
├─ client/
│  ├─ index.html
│  ├─ vite.config.js            Vite config, dev proxy
│  ├─ dist/                     built frontend (git-ignored)
│  └─ src/
│     ├─ main.jsx               React entry
│     ├─ App.jsx                routes and guards
│     ├─ styles.css             all styles and themes
│     ├─ pages/                 22 page components (see FRONTEND.md)
│     ├─ components/            Modal, MeetingForm, Assistant, forms, etc.
│     ├─ context/               Auth, Workspace, Chat, Notifications, Toast, Branding
│     ├─ layout/AppShell.jsx    sidebar, top bar, assistant, search, reminders
│     └─ lib/                   api, format, meetings, brand helpers
├─ server/
│  ├─ index.js                  starts HTTP server
│  ├─ app.js                    Express app, mounts routes and static app
│  ├─ config.js                 reads .env into config blocks
│  ├─ auth.js                   JWT cookie auth
│  ├─ db.js                     SQLite connection and schema
│  ├─ schema.sql                all table definitions
│  ├─ seed.js                   demo account and sample data
│  ├─ http.js, utils.js         helpers
│  ├─ assets/sample-class-recording.wav
│  ├─ python/transcribe.py      faster-whisper transcription
│  ├─ routes/                   25 route modules (see BACKEND.md / API.md)
│  └─ services/                 22 service modules (see BACKEND.md)
└─ data/                        local runtime data (git-ignored)
   ├─ coco.db (+ -wal, -shm)    SQLite database
   ├─ uploads/                  uploaded recordings
   ├─ whisper-models/           local Whisper model files
   └─ branding/                 uploaded Coco image
```

## Start commands

| Command | What it does |
| --- | --- |
| `npm install` | Install Node packages |
| `npm run build` | Build frontend into `client/dist` |
| `npm start` | Run API + built app on port 5000 |
| `npm run dev` | API with watch + Vite dev server |
| `npm run seed` | Seed the demo account |
| `npm test` | Run `server/tests/*.test.js` if present |

## Demo account

Email: `demo@coco.study`
Password: `CocoDemo123!`
