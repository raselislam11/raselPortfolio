# Rasel — Portfolio

Backend-focused Full Stack Developer | TypeScript, Node.js, PostgreSQL.
Portfolio of Rasel, a diploma CST student from Bangladesh.

Single-scroll site (`/`) with Hero, About, Skills, Projects and Contact
sections, plus a case-study page per project at `/projects/[slug]`.
3D (React Three Fiber) is decoration only: it lazy-loads, is skipped for
`prefers-reduced-motion`, and the Skills 3D is skipped on mobile/low-power
devices in favour of the always-rendered 2D grid. No 3D model files are used
(code-only geometry), so there are no heavy assets.

## Stack

Next.js 16 (App Router) · TypeScript (strict) · Tailwind CSS v4 ·
React Three Fiber + drei + three (lazy, `ssr: false`) · Framer Motion ·
Zod · PostgreSQL + Drizzle ORM

## Run locally

```bash
npm install
cp .env.example .env.local   # then put YOUR values in .env.local
npm run dev                  # http://localhost:3000
```

Checks:

```bash
npm run lint
npm run build
```

## Environment variables

| Variable | Required for | Notes |
| --- | --- | --- |
| `DATABASE_URL` | Contact API (Milestone 5 TODO) | Your own PostgreSQL URL, e.g. Neon/Supabase/local. Never commit `.env.local`. |
| `NEXT_PUBLIC_SITE_URL` | SEO / Open Graph absolute URLs | `http://localhost:3000` locally; your production domain on Vercel. |

Database (once DATABASE_URL is set):

```bash
npm run db:generate   # create a migration from src/lib/db.ts schema
npm run db:migrate    # apply migrations (drizzle/0000_unique_blade.sql exists)
```

## Still TODO (intentionally, by design)

- `src/lib/validators.ts` — Rasel writes the Zod `contactMessageSchema`.
- `src/app/api/contact/route.ts` — Rasel writes the POST handler
  (rate-limit → parse → validate → insert → 201/400/429/500). Until then it
  returns `501` and the contact form shows that message honestly.
- Milestone 8 (scroll-driven 3D) is a plan only — see the chat summary for
  the `ScrollControls`/`useScroll` design Rasel implements next.

## Projects data

Edit `src/data/projects.ts` (3 placeholders) and images in `public/images/`
to replace placeholder content with real projects. Slugs, stack, links and
the case-study text (`problem`, `keyDecision`, `hardestChallenge`) all live
there; pages render from it automatically.

## Deploy checklist (Vercel)

1. Push the repo to GitHub (`.env.local` is git-ignored — verify it is absent).
2. In Vercel: **Add New Project** → import the repo. Framework preset:
   **Next.js** (auto-detected). Root directory: `./`. Leave build/output
   settings at defaults (`npm run build` / Next.js output).
3. **Settings → Environment Variables** — add for Production (and Preview if wanted):
   - `DATABASE_URL` = your hosted PostgreSQL URL (use a pooled/SSL URL if your provider gives one; e.g. Neon `?sslmode=require`).
   - `NEXT_PUBLIC_SITE_URL` = `https://<your-domain>` (no trailing slash).
4. Run the DB migration against that database first:
   `DATABASE_URL="<prod-url>" npm run db:migrate` (locally, with the prod URL in your shell only — never commit it).
5. **Deploy**. Then verify on the production URL:
   - `/` loads, navbar anchors scroll to sections, focus ring visible by keyboard.
   - `/projects/task-api-service` (any slug from `projects.ts`) renders; a bad slug returns 404.
   - `/opengraph-image`, `/sitemap.xml`, `/robots.txt` return 200.
   - `POST /api/contact` returns `501` until the Milestone 5 handler is written (expected at this stage).
6. Local pre-flight before pushing: `npm run lint && npm run build` must pass.
   Known harmless warning on some machines: Turbopack ignoring a
   `package-lock.json` found in a *parent* folder outside the repo.
7. Optional, after custom domain is attached: update `NEXT_PUBLIC_SITE_URL`
   to the custom domain and redeploy so OG/sitemap URLs match.
