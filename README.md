# To-Do List (React + Vite + TypeScript)

A to-do list app built with **React**, **Vite**, and **TypeScript**. Tasks are stored in **Render Postgres** when `DATABASE_URL` is set (recommended for Render), with a local JSON-file fallback (`server/data.json`) when it is not.

## Features
- Email/password authentication (create account, sign in, sign out)
- **My Tasks**: personal tasks scoped to your account (private)
- **Teams**: create teams, add members by registered email, and collaborate in shared team workspaces
- **Team Tasks**: visible to all team members, with assignment to a team member, deadlines, progress, and milestone updates
- Sidebar navigation for **My Tasks** and team workspaces
- Optional deadlines (date & time) with relative due labels (e.g., overdue, due tomorrow)
- Task progress (0–100%) with a progress bar/slider
- Timestamped milestone/progress updates per task (with progress checkpoints)
- Filter by All / Pending / Overdue / Completed (with full details visible for completed tasks)
- Durable storage on Render via Postgres (`DATABASE_URL`)

## Requirements
- Node.js + npm
- Optional for local dev: a Postgres database (`DATABASE_URL`), otherwise local JSON fallback is used

## Setup
```bash
npm install
```

## Run locally (frontend + backend)
```bash
npm run dev:all
```
- Frontend (Vite): http://localhost:5173
- Backend API: http://localhost:3001 (`/api/tasks`)

You can also run them separately:
```bash
npm run server
npm run dev
```

## Build
```bash
npm run build
npm run preview
```

## Deploy on Render (data preserved)
This repo includes `render.yaml` to provision a web service and a Postgres database.

1. Push this repo to GitHub.
2. In [Render](https://render.com), create a new **Blueprint** and select this repo. The blueprint creates/links `todo-db`, sets `DATABASE_URL`, and generates `JWT_SECRET` for the web service.
3. If you deploy manually (without the blueprint), create a **Postgres** instance and a **Web Service**, then add environment variables:
   - `DATABASE_URL` = your Render Postgres connection string
   - `JWT_SECRET` = a long random secret (required for authentication cookies/tokens)
4. Web Service settings (manual):
   - **Build Command:** `npm install --include=dev && npm run build`
   - **Start Command:** `npm start`

The server creates/migrates the required tables automatically on startup (`users`, `teams`, `team_members`, `tasks`, `task_updates`, including team/assignment columns).

## Notes
- **Data preservation:** while the Render Postgres instance is active and `DATABASE_URL` is configured, tasks are stored in Postgres and preserved across deploys/restarts. Free database expiration is separate from deploys and can suspend the database.
- Without `DATABASE_URL`, the server falls back to `server/data.json` (local/dev use; not durable on Render).
- The production server serves the `dist/` frontend and the `/api/*` backend from the same service.
- `server/data.json` is ignored by git. An empty example is in `server/data.example.json`.

### Recovering an expired Render database

If Render marks `todo-db` as expired or suspended, the app cannot access its Postgres data until the database is made available again. Check the dashboard for the current deadline and available actions; the warning for this instance said its data would be deleted in 13 days unless upgraded. Treat expiration notices as time-sensitive.

Choose a recovery path:

1. **Upgrade the existing Render database to retain its data.** Use the database's Plan settings in Render and follow the current upgrade instructions before the deletion deadline. After upgrading, update `plan: free` in `render.yaml` to the corresponding paid plan value so future Blueprint syncs match the dashboard configuration. Confirm the database is ready before relying on the app.
2. **Move to a different PostgreSQL provider.** Create a database with a provider whose current plan and retention terms meet your needs. Update `render.yaml` by removing the top-level `databases:` entry and the `fromDatabase:` mapping for `DATABASE_URL`, then set `DATABASE_URL` directly in the `todo-app` service's Render environment. This starts with a new database; it does not migrate data from the suspended instance. Review the provider's current pricing, limits, and retention policy before choosing a plan.
3. **Recreate a free Render database.** Delete the expired database and re-sync the Blueprint to provision a new one. This is a fresh database and does not restore the old data; confirm the current free-plan limits and expiration policy in Render.

The local `server/data.json` fallback is not an automatic backup or restore source for the Render database.
