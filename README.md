# Strack (Skill Tracker)

A personal productivity app to track your skills, write rich-text notes, keep a daily journal with tasks, and see your consistency on a yearly activity graph. It works as an installable PWA and keeps notes in the browser first, then syncs them to a database when you sign in.

<!-- Add a screenshot or a short GIF here, e.g. ![Dashboard](public/images/dashboard.png) -->

## Features

- **Google sign-in** with NextAuth and database sessions
- **Notes** with a rich-text editor (Tiptap): headings, highlight, text colour, font size, images, code blocks
- **List notes** with checkable items, categories and starred notes
- **Grid, list and card views** with search on the home page
- **Daily journal and tasks**: write about your day and add tasks per date
- **Activity graph**: the last 365 days, based on completed tasks
- **Skills**: add and remove the skills you are working on
- **Public notes**: share a note by link, optionally protected by a password
- **Local-first notes**: notes are stored in `localStorage` and synced to the database after login
- **PWA**: installable, with a manifest and a service worker
- **Light and dark theme**

## Tech stack

| Area | Tools |
|---|---|
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| Styling | Tailwind CSS 4 |
| Editor | Tiptap 3 (with a custom font-size extension) |
| Auth | NextAuth v4, Google provider, Prisma adapter |
| Database | PostgreSQL with Prisma 7 (`@prisma/adapter-pg`) |
| Icons | Lucide, React Icons |
| PWA | Web app manifest and a service worker (`public/sw.js`) |

## Getting started

You need Node.js 20.19 or newer, npm, a PostgreSQL database and a Google OAuth client.

```bash
git clone https://github.com/oneWritesCode/strack.git
cd strack
npm install
cp .env.example .env
# fill in the values (see below)
npx prisma migrate dev
npm run dev
```

Open http://localhost:3000.

`npm install` also runs `prisma generate` (see the `postinstall` script).

## Environment variables

Create a `.env` file from `.env.example`.

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `NEXTAUTH_SECRET` | Random secret used by NextAuth. Generate one with `openssl rand -base64 32` |
| `NEXTAUTH_URL` | Site address, e.g. `http://localhost:3000` |
| `GOOGLE_CLIENT_ID` | Google OAuth client id |
| `GOOGLE_CLIENT_SECRET` | Google OAuth client secret |

To get Google keys, create an OAuth client in the [Google Cloud Console](https://console.cloud.google.com/apis/credentials) and add `http://localhost:3000/api/auth/callback/google` as an authorised redirect URI.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Production build |
| `npm start` | Serve the production build |
| `npm run lint` | Run ESLint |

## Project structure

```
app/
  (root)/            Routes: home, dashboard, day, notes, public-note, profile, clock, terms, privacy
  api/
    auth/            NextAuth handler
    notes/           Notes: list, create or update, delete (+ public-note/[id])
    journal/         Journal entries (+ [date])
    skills/          Skills (+ [id])
    graph/           Completed-task counts for the activity graph
  components/        Navbar, Editor, Graph, Todos, DailyTodoList, InstallPWA, ...
  pages/             Page-level views (Home, NoteViewer, DayViewer, YourDay, ...)
  context/           Theme context
  extensions/        Custom Tiptap font-size extension
  lib/               auth, prisma client, constants, syncNotes
prisma/              Schema and migrations
public/              Manifest, service worker, icons, images
```

## Data model

Defined in `prisma/schema.prisma`:

- **User**, **Account**, **Session**: NextAuth tables
- **Skill**: a skill name per user
- **Journal**: one entry per user and date, with many **Task** rows (title, completed)
- **Note**: title, content (plain text, HTML and Tiptap JSON), category, starred, public flag, optional password, book view flag
- **NoteItem**: checklist items belonging to a list note

## How it works

### Local-first notes
Notes are saved in `localStorage` first, so the app feels instant. After the user signs in, `app/lib/syncNotes.ts` compares local notes with the ones in the database and uploads any that are missing. Notes are then read and written through `/api/notes`.

### Authentication
Google sign-in goes through NextAuth with the Prisma adapter. Sessions are stored in the database. API routes call `getServerSession` and return `401` when there is no user.

### Activity graph
`/api/graph` returns the number of completed tasks per day for the last 365 days. The `Graph` component turns it into a calendar-style grid.

### Public notes
A note can be marked public and given a password. Anyone with the link can open `/public-note/<id>`; the password is asked for before editing.

### PWA
`public/manifest.json` makes the app installable, `public/sw.js` caches the app shell, and `InstallPWA.tsx` shows an install button when the browser allows it.

## Deployment

The app deploys to Vercel. Add the environment variables above in the project settings, set `NEXTAUTH_URL` to your production URL, and add the production callback URL to your Google OAuth client. Run `npx prisma migrate deploy` against the production database.

## Roadmap

- Move note sync from per-note requests to one batched request
- Handle edit conflicts between devices
- Hash public-note passwords
- Add tests for the API routes and the sync logic
- Finish the Clock page

## License

Add a license file (for example MIT) and mention it here.
