# Challenge Portal — 

Hiring portal for embroidery digitizers


## About us

Vitor Bordados is a company based in Blumenau, Santa Catarina, focused on
supplying embroidery designs and serving small-quantity orders.
The portal connects the company with embroidery professionals and organizes the
entire selection process in one place.

## Features

- Candidate registration and login through Supabase Auth.
- Role-based access control: candidate and administrator.
- Professional profile with Wilcom experience, skill level, language, location,
  portfolio, and description.
- Challenge publishing with a brief and reference files.
- Submission of result files in embroidery and image formats.
- Admin dashboard with candidates, submissions, files, and evaluations.
- Application status updates to submitted, under review, approved, or
  disqualified.
- Institutional “Quem somos” screen.

## Stack

- React + Vite
- Supabase Auth, PostgreSQL, and Storage
- Lucide React
- Vercel for frontend hosting

## Run locally

```bash
pnpm install
pnpm dev
```

Create a `.env` file with the public Supabase variables:

```env
VITE_SUPABASE_URL=https://seu-projeto.supabase.co
VITE_SUPABASE_PUBLISHABLE_KEY=sua_chave_publica
```

Never put the Supabase secret key in a `VITE_` variable or in the
frontend.

## Database

Run `database/supabase-schema.sql` in the Supabase SQL Editor. For databases
that already have the tables, also run the migrations in
`database/migrations/`.

## Production on Vercel

Set `VITE_SUPABASE_URL` and `VITE_SUPABASE_PUBLISHABLE_KEY` in the Vercel
**Production** environment and deploy again after any change.

The `vercel.json` file keeps the React application routes working,
including `/admin/login`.

## Main structure

- `src/main.jsx` — application entry point and candidate navigation.
- `src/components/Login.jsx` — authentication.
- `src/components/Dashboard.jsx` — candidate overview.
- `src/components/Desafio.jsx` — brief, references, and file submission.
- `src/components/Admin.jsx` — admin dashboard.
- `src/components/QuemSomos.jsx` — institutional presentation.
- `src/styles.css` — visual identity and responsiveness.
- `database/` — Supabase schema and migrations.
- `public/logo.png` — Vitor Bordados logo.
