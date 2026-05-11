# SEEKLab

SEEKLab stands for Smart Education & Engagement Knowledge Lab. It is a browser-based academic operating system built inside the `SIGLA` folder for scheduling, academics, communication, documents, careers, analytics, and shared schedule publishing.

## Stack

- Frontend: Next.js 16, React, Tailwind CSS, Framer Motion, Zustand
- Backend: Node.js, Express, JWT auth, Zod validation
- Database: PostgreSQL schema and seed included
- Shared layer: reusable constants and scheduling helpers in `packages/shared`

## Project Structure

Core folders:

- `apps/api` for the Express API and scheduling engine
- `apps/web` for the Next.js frontend
- `packages/shared` for shared constants and scheduling helpers
- `database` for the PostgreSQL schema and seed data
- `docs` for setup and architecture notes
- `scripts` for startup and recovery helpers
- `electron` for the desktop wrapper

```text
SIGLA/
|- apps/
|  |- api/
|  \- web/
|- packages/
|  \- shared/
|- database/
|- docs/
|- scripts/
\- electron/
```

## Functional Modules

- Smart dashboard with live stats, schedules, announcements, and recommendations
- Academic system with course registration, conflict detection, transcript view, and degree progress
- Professor management with availability, consultation booking, and workload balancing
- Smart scheduling engine for classes, thesis defenses, and consultations with odd/even week support
- Communication system with announcement publishing and threaded messaging
- Career module with resume builder, skills tracker, and job matching
- Document request system
- Analytics for risk, performance trends, workload utilization, and scheduling conflicts
- Reports with export tools, sync tools, and reset controls
- Google Sheets schedule sync for shared viewing

## Local Run

1. Copy `.env.example` to `.env`.
2. Set a private value for `ADMIN_SEED_PASSWORD` in `.env`.
3. Install dependencies from the SIGLA root:

```bash
npm install
```

4. Start both services:

```bash
npm run dev
```

5. Open the frontend at `http://localhost:3000`.
6. The API runs at `http://localhost:4000/api`.

## Easiest Windows Start

If you want the browser app to open directly without manually starting multiple terminals:

1. Double-click [START-SEEKLab-IN-BROWSER.cmd](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/START-SEEKLab-IN-BROWSER.cmd)
2. Wait for it to start the API and web app
3. It will open [http://localhost:3000](http://localhost:3000) automatically

Alternative launcher:

- [Open-SEEKLab-Web.cmd](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/Open-SEEKLab-Web.cmd)

If the app was left in a broken or half-running state, run:

- [Restart-SEEKLab.ps1](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/scripts/Restart-SEEKLab.ps1)

Logs are written to:

- [C:\Users\hp15t\OneDrive\Documents\Playground\SIGLA\.seeklab-web.log](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/.seeklab-web.log)
- [C:\Users\hp15t\OneDrive\Documents\Playground\SIGLA\.seeklab-api.log](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/.seeklab-api.log)

## Desktop App Build

SEEKLab can also be wrapped as a Windows desktop application through Electron.

Development desktop mode:

```bash
npm run desktop:dev
```

Installable Windows build:

```bash
npm run desktop:build
```

Or double-click:

- [Build-SEEKLab-Desktop.cmd](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/Build-SEEKLab-Desktop.cmd)

The packaged installer output goes to:

- `dist-desktop/`

## Environment Variables

```bash
JWT_SECRET=change-me-in-production
ADMIN_SEED_PASSWORD=replace-with-a-private-admin-password
PORT=4000
CLIENT_ORIGIN=http://localhost:3000
CLIENT_ORIGINS=http://localhost:3000
NEXT_PUBLIC_API_BASE_URL=http://localhost:4000/api
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/seeklab
DATA_STORE_FILE=apps/api/data-store.json
GOOGLE_SHEETS_SYNC_URL=
GOOGLE_SHEETS_VIEW_URL=
GOOGLE_SHEETS_SYNC_SECRET=
```

## Notes

- The frontend does not reveal admin credentials.
- The admin seed password is injected through environment variables so it is not exposed in browser code.
- The shipped API uses seeded runtime data for demo reliability.
- For shared schedule publishing, use [GOOGLE_SHEETS_SETUP.md](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/docs/GOOGLE_SHEETS_SETUP.md).
- For published browser deployment, use [DEPLOYMENT.md](C:/Users/hp15t/OneDrive/Documents/Playground/SIGLA/docs/DEPLOYMENT.md).
