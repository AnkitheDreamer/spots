# SPOTS

Discover, post, rate, save and comment on the best places to explore — **hidden gems, sunset
views, food spots, date nights and late-night hangs**.

A youthful editorial travel aesthetic: warm off-white canvas, acid-lime accents, Space Grotesk
headlines. Built mobile-first with a bottom navigation on phones and a map-plus-feed layout on
desktop.

Built with Next.js 16 (App Router, TypeScript, Tailwind), Supabase (Postgres, Auth with Google,
Storage), and Prisma 7.

## Features

- **Explore feed** — "where are we exploring?" search, vibe filters (Hidden Gems, Sunset, Food,
  Dates, Nature, Free, Late Night), Spot of the Day, Near You, Trending, Uncharted and
  Recently viewed sections.
- **Interactive map** — full map on the Map tab (mobile) and a sticky map panel on desktop.
- **Spot pages** — photo gallery, star rating, saves + visit counts, best time, price level,
  difficulty, safety, quick reactions, visitor photos, comments with "helpful" marks, and a
  sticky Save / I Visited bar on mobile.
- **3-step posting flow** — upload photos and pin a location, add details and vibe tags, preview
  and publish. Drafts autosave to the browser.
- **Explorer passport** — avatar, bio, XP progress toward explorer badges, cities explored,
  posted / saved / visited collections, and a top-explorers leaderboard.
- **Social** — 1–5 star ratings (the poster earns star points), saves, visits, six quick
  reactions, visitor photos, and helpful comments.

## Getting started

### 1. Create a Supabase project

1. Sign up at <https://supabase.com> and create a project.
2. Enable **Google** login: Dashboard → Authentication → Providers → Google → enable.
   (Site URL should be `http://localhost:3000` and add `http://localhost:3000/auth/callback`
   to Redirect URLs in Authentication → URL Configuration.)
3. Create the photo bucket: open **SQL Editor** and run the contents of [`supabase/storage.sql`](supabase/storage.sql).

### 2. Add environment variables

Copy the values into `.env` and `.env.local` (see the templates already in the repo):

- `NEXT_PUBLIC_SUPABASE_URL` — project URL (Settings → API)
- `NEXT_PUBLIC_SUPABASE_ANON_KEY` — anon/public key (Settings → API)
- `SUPABASE_SERVICE_ROLE_KEY` — service role key (Settings → API, keep secret)
- `DATABASE_URL` — connection string (Settings → Database → Connection string →
  *transaction pooler*, port **6543**) — goes in both `.env` and `.env.local`

> Note: for Prisma CLI commands (`prisma db push`, `prisma migrate`) use the **session pooler**
> connection string (port **5432**) instead — the transaction pooler can hang the CLI.

### 3. Set up the database

```bash
npm install
npx prisma db push          # syncs tables (use the session-pooler URL from step 2)
npm run db:seed             # adds demo spots, comments, ratings, saves, visits & reactions
```

### 4. Run it

```bash
npm run dev
```

Open <http://localhost:3000>.

## Scripts

| Command                 | Purpose                          |
| ----------------------- | -------------------------------- |
| `npm run dev`           | Start the dev server             |
| `npm run build`         | Production build                 |
| `npm run typecheck`     | TypeScript check                 |
| `npm run lint`          | ESLint                           |
| `npm run db:seed`       | Seed demo data                   |

## Project structure

- `src/app` — routes: `/` explore feed, `/map`, `/spots/[id]`, `/spots/new`, `/saved`,
  `/profile`, `/auth/*`
- `src/app/actions.ts` — server actions (create spot, rate, comment, like, save, visit, react,
  helpful, visitor photo, bio)
- `src/middleware.ts` — middleware: session refresh + auth-gated routes
- `src/components` — UI components (cards, maps, reaction bar, create flow, profile tabs…)
- `src/lib` — Prisma client, Supabase clients, auth helpers, data queries, vibes/reactions/badges
- `prisma/` — schema and seed script
- `supabase/storage.sql` — one-time storage bucket setup
