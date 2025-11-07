# ExportHub (wired version)

## Setup
1) Push this repo to GitHub.
2) In **GitHub → Settings → Secrets and variables → Actions → New repository secret**:
   - Name: `VITE_API_BASE`
   - Value: your backend URL (e.g. `https://exporthub-backend.onrender.com`)

The Pages workflow uses that secret to create `frontend/.env` at build time.

## Backend (Render)
- RootDir: `backend`
- Build: `npm i`
- Start: `node server.mjs`
- Add environment variable: `ALLOWED_ORIGINS` with your Pages origin(s), e.g.
  `https://your-user.github.io,https://your-user.github.io/your-repo`

## Local dev
- Backend: `cd backend && npm i && node server.mjs`
- Frontend: `cd frontend && npm i && echo VITE_API_BASE=http://localhost:3001 > .env && npm run dev`

> This project is **legal-first**. Use only official APIs, only export data you own, and follow platform terms.
