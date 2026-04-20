# Project Conventions

## Supabase

- **Project Ref:** `wgucwsfhfbfwpkujaiwu`
- **Dashboard:** https://supabase.com/dashboard/project/wgucwsfhfbfwpkujaiwu

### Migrations (MANDATORY)

**ALWAYS** create a migration file before modifying the database:

```
supabase/migrations/
└── YYYYMMDDHHMMSS_description.sql
```

Example: `20260420143000_create_contacts_table.sql`

**NEVER:**
- Modify the DB directly via the dashboard without a migration
- Use the SQL Editor for permanent changes
- Apply changes without a versioned migration file

**Process:**
1. Create the migration file in `supabase/migrations/`
2. Write the SQL (CREATE, ALTER, etc.)
3. Apply via MCP (`apply_migration`) or `supabase db push`
4. Commit the migration file

### Row Level Security (RLS)

- Enable RLS on **every** table
- Write explicit policies for each operation (SELECT, INSERT, UPDATE, DELETE)
- Test policies against the relevant auth contexts before shipping

## Stack

| Area | Technology |
|------|------------|
| Build | Vite |
| Frontend | React 18 + TypeScript |
| Styling | Tailwind CSS + shadcn/ui |
| Routing | React Router v6 |
| State / data | TanStack Query |
| Forms | React Hook Form + Zod |
| Backend | Supabase (client ready; usage depends on feature scope) |
| i18n | react-i18next |

## Internationalization (i18n)

Translation infrastructure is wired for **4 locales**:

| Code | Language |
|------|----------|
| `fr` | Français |
| `en` | English |
| `de` | Deutsch |
| `lu` | Lëtzebuergesch |

```
src/locales/
├── fr/translation.json
├── en/translation.json
├── de/translation.json
└── lu/translation.json
```

**Rules:**
- No hardcoded user-facing text in components — always go through `useTranslation()`.
- Translation keys in English, dot notation: `common.buttons.submit`.
- When adding a key, add it to **all** locale files at once.
- The active locale set for any given release is a product decision (e.g., the Pipeline v0.1 prototype ships English only); the infrastructure supports all four.

## Responsive Design

Mobile-first baseline, with these breakpoints:

| Breakpoint | Min width | Target |
|------------|-----------|--------|
| `sm` | 640px | Large mobile |
| `md` | 768px | Tablet |
| `lg` | 1024px | Desktop |
| `xl` | 1280px | Large desktop |

- Start from the mobile layout.
- Use Tailwind responsive prefixes (`sm:`, `md:`, `lg:`, `xl:`).
- No horizontal scroll at any breakpoint.
- Per-project requirements may narrow the supported range (e.g., Pipeline v0.1 targets 1280px+ only).

## SEO

- Each page gets a unique, descriptive `<title>`.
- Each page gets a `<meta name="description">`.
- Use semantic HTML (`<header>`, `<main>`, `<nav>`, `<article>`…).
- Images need descriptive `alt` attributes.
- Use clean, readable URLs.
- Add Open Graph tags for shareable pages.

Use a `<SEO>` component per page:

```tsx
<SEO
  title="Page title"
  description="Search-friendly description"
/>
```

## Code Quality

### TypeScript

- Strict mode is on.
- No `any` unless there is an explicit, documented reason.
- Interfaces for all component props.
- Types for all API responses.

### Naming

| Kind | Convention | Example |
|------|------------|---------|
| Components | PascalCase | `UserProfile.tsx` |
| Hooks | `use` + camelCase | `useAuth.ts` |
| Utilities | camelCase | `formatDate.ts` |
| Types | PascalCase | `UserType` |
| Constants | UPPER_SNAKE_CASE | `API_URL` |

### Imports

Always use the `@/` alias:

```ts
import { Button } from '@/components/ui/button'
import { useAuth } from '@/hooks/useAuth'
```

### Component structure

```tsx
// 1. Imports
import { useState } from 'react'

// 2. Types
interface Props {
  title: string
}

// 3. Component
export function MyComponent({ title }: Props) {
  // 4. Hooks
  const [state, setState] = useState()

  // 5. Handlers
  const handleClick = () => {}

  // 6. Render
  return <div>{title}</div>
}
```

### Files

- One component per file.
- File name matches the component name.
- Use index files for grouped exports.

## Project Structure

```
src/
├── components/
│   ├── ui/              # shadcn/ui primitives — do not edit
│   ├── layout/          # Header, Footer, Sidebar
│   └── features/        # Feature-specific components
├── hooks/               # Custom hooks
├── lib/                 # Utilities (cn, i18n, etc.)
├── locales/             # Translation JSON
├── pages/               # Route pages
├── services/            # External clients (Supabase)
└── types/               # Global TypeScript types
```

## Commands

```bash
npm run dev      # Dev server
npm run build    # Production build
npm run preview  # Preview built output
npm run lint     # Lint
```

## Environment Variables

| Variable | Description |
|----------|-------------|
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase public anon key |

## Git

### Commit format

`type: description`

| Type | Meaning |
|------|---------|
| `feat:` | New feature |
| `fix:` | Bug fix |
| `refactor:` | Refactor without behavior change |
| `style:` | Formatting / CSS only |
| `docs:` | Documentation |
| `test:` | Tests |
| `chore:` | Tooling / maintenance |

### Branches

- `main` — production
- `develop` — integration
- `feature/xxx` — new features
- `fix/xxx` — bug fixes
