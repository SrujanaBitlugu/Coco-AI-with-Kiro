# COCO AI — Documentation Index

Project folder: `C:\Users\Dell\COCO-AI`
Local app: http://localhost:5000

The documents are split by area:

| File | Covers |
| --- | --- |
| [../PROJECT_LOG.md](../PROJECT_LOG.md) | End-to-end work log: what was built, what was tested, current state |
| [FRONTEND.md](FRONTEND.md) | React client: pages, components, routing, state, styling |
| [BACKEND.md](BACKEND.md) | Express server: routes layer, services, database, auth, jobs |
| [API.md](API.md) | Every HTTP endpoint, grouped by base path, with access notes |
| [INDEX.md](INDEX.md) | File-by-file map of the project |
| [GIT.md](GIT.md) | Git and GitHub readiness: ignore rules, first commit steps |
| [KEY_SETUP.md](KEY_SETUP.md) | How to get each provider key and connect the apps |
| [TESTING.md](TESTING.md) | What was checked and how to check it again |

Quick facts:
- Demo login: `demo@coco.study` / `CocoDemo123!`
- Assistant name: Kiro
- Keys live in `.env` only. It is git-ignored. Never commit it.
- Without keys, these connectors stay off: Attendee bot, AI provider, Gmail,
  WhatsApp. Everything else works.
