# Redent

A Next.js student academic assistant interface for organizing classes, assignments, routines, and reminders.

## Requirements

- Node.js compatible with the installed Next.js version
- npm

## Local development

```sh
npm install
npm run dev
```

Open the URL printed by Next.js (usually `http://localhost:3000`). Use `npm run build` to create a production build and `npm start` to serve that build. Run `npm run lint` for ESLint.

## Main routes

- `/` — product landing page
- `/login` — login and account entry
- `/dashboard` — academic dashboard
- `/reset-password` and `/update-password` — password recovery pages

## Source layout

- `app/` — App Router pages and layout
- `components/`, `context/`, `lib/`, and `types/` — shared interface and app code
- `pages/` — API routes and legacy route handlers

Review the authentication and persistence configuration before deploying; a successful local build does not configure production identity or data storage.