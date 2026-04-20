# Pipeline

A minimal CRM for sales reps and managers. Prototype (v0.1).

## What it does

Pipeline gives sales reps a fast way to manage contacts, track deals through a simple four-stage pipeline, and keep notes between calls — while giving sales managers a single dashboard view of team performance.

**v0.1 scope (5 user stories):**

1. Manage contacts (create, edit, delete — with cascading deletes).
2. Create deals linked to a contact (title, value EUR, stage).
3. Move deals through stages: **New → Qualified → Won → Lost**.
4. Add notes to a contact or a deal, most recent first.
5. Team dashboard with KPI cards and deals-by-stage view.

See the full PRD for acceptance criteria and non-goals.

## Stack

- Vite + React 18 + TypeScript
- Tailwind CSS + shadcn/ui + lucide-react
- React Router v6
- TanStack Query
- React Hook Form + Zod
- react-i18next (infrastructure wired for fr / en / de / lu; UI ships English for v0.1)
- Supabase client (provisioned for v0.2; v0.1 uses in-memory state per the PRD)

## Getting started

```bash
npm install
npm run dev
```

Then open the local URL Vite prints (default `http://localhost:5173`).

## Scripts

| Command | Purpose |
|---------|---------|
| `npm run dev` | Start the Vite dev server |
| `npm run build` | Type-check + build for production |
| `npm run preview` | Preview the production build |
| `npm run lint` | Lint |

## Environment

Create a `.env` in the project root:

```
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<anon-key>
```

The Supabase client is wired in `src/services/supabase.ts` but is not consumed by v0.1 features — it is kept ready for the v0.2 persistence milestone.

## Project structure

```
src/
├── components/
│   ├── ui/         shadcn/ui primitives
│   ├── layout/     shared layout
│   └── features/   feature components
├── hooks/          custom hooks
├── lib/            utilities (cn, i18n init)
├── locales/        fr/en/de/lu translation JSON
├── pages/          route pages
├── services/       Supabase client, external services
└── types/          global TypeScript types

supabase/
└── migrations/     versioned SQL (used once persistence lands in v0.2)
```

## Conventions

See [`CLAUDE.md`](./CLAUDE.md) for the full conventions (migrations, RLS, i18n, SEO, naming, commit style).

## Release plan

| Milestone | Scope |
|-----------|-------|
| **v0.1** (this prototype) | All 5 user stories, in-memory state, single-user |
| **v0.2** (next) | Supabase persistence, drag-and-drop board, contact search |
| **v0.3** | Auth, multi-user, activity timeline |
