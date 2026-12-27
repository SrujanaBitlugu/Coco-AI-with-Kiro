# Git and GitHub

Current state: the project folder is **not** a Git repository yet.
A Git repository has not been started, and nothing has been pushed.

## What is ignored (`.gitignore`)

```
node_modules/
.env
.env.local
.env.*.local
data/*.db
data/*.db-shm
data/*.db-wal
data/uploads/
data/whisper-models/
data/branding/
client/dist/
dist/
.vite/
*.log
.DS_Store
Thumbs.db
```

This keeps secrets, the local database, recordings, model files, user images
and build output out of Git.

## Rules for this project

- Never commit `.env`. Only `.env.example` goes to Git.
- Never put API keys, passcodes or personal account details in docs or code.
- `.env.example` documents every variable name with empty or safe values.
- `PROJECT_LOG.md` and `docs/` contain no secret values.

## First commit (when you want to publish)

Run from the project folder in Git Bash:

```bash
git init
git add .
git status              # check that .env and data/ are NOT listed
git commit -m "COCO AI with Kiro: student assistant, meeting reports, study tools"
git branch -M main
git remote add origin https://github.com/<your-user>/<your-repo>.git
git push -u origin main
```

Only push when you are ready to make the repository public or private on your
GitHub account. Pushing is your decision; it was not done here.

## GitHub checklist

- [ ] `.env` is not tracked (`git status` shows no `.env`).
- [ ] `data/` is not tracked.
- [ ] `README.md` and `docs/` explain setup and key steps.
- [ ] `JWT_SECRET` in `.env` is a long random value, not the example value.
- [ ] Real API keys are added only on the machine that runs the app.
- [ ] Optional: add a LICENSE file if you want others to reuse the code.
