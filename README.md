# Humor Admin Panel

Admin and data-model dashboard for the **Humor Studies Project**, built
during a Columbia University summer studio course run in startup format:
cross-functional subteams, weekly ship cycles, and distinct ownership
for product, data, and infrastructure.

I was on the **Infrastructure subteam**, responsible for authentication,
protected routing, and the Supabase integration that the rest of the
application sits on.

## What the app does

The Humor Studies Project collects and analyzes humor-related web
content at scale, combining targeted web scraping with generative-AI
summarization. This admin panel is the operations surface for the
project: superadmins manage prompts, inspect the domain model, and
review pipeline output through a single authenticated dashboard.

Top-level routes:

- `/admin` - superadmin control surface
- `/prompt-chain` - generative-AI prompt pipeline inspection
- `/domain-model` - data model and schema visualization (rendered via Mermaid)
- `/login` - Supabase auth entry

## Architecture: authentication and protected routing

The core infrastructure contribution is a two-layer authentication gate
so that no protected route is reachable by an unauthenticated user, and
no admin surface is reachable by a signed-in non-admin.

**Layer 1 - Edge middleware (`middleware.ts`)**

Runs on every request. Refreshes the Supabase session, matches the path
against `PROTECTED_PREFIXES = ["/admin", "/prompt-chain", "/domain-model"]`,
and redirects anonymous visitors to `/login?next=<original-path>` so
they bounce back to the intended page after sign-in.

**Layer 2 - Superadmin check inside protected layouts**

Even after a signed-in user clears the middleware, `app/admin/layout.tsx`
and `app/domain-model/page.tsx` re-verify the user's superadmin role
server-side. Compromising either layer in isolation is not enough to
see admin data.

This defense-in-depth pattern was deliberate: the middleware alone
would be a single point of failure if any matcher rule had a gap, and
a layout check alone would run too late to protect API routes reached
through a non-page entry.

## Tech stack

| Layer | Choice |
|-------|--------|
| Framework | Next.js 16 (App Router) |
| UI | React 19, Tailwind CSS 4 |
| Language | TypeScript 5 |
| Auth / DB | Supabase (SSR auth, Postgres backend) |
| Diagrams | Mermaid 11 |
| Deploy | Vercel |

## Screenshot

## Admin surface

The authenticated admin panel manages 16 data tables backing the
AlmostCracked.AI humor generation pipeline — users, images, caption
examples, LLM prompt chains and responses, and access control via
signup domains and whitelisted emails.

### Dashboard
![Humor admin dashboard](./screenshot-dashboard.png)

### LLM prompt chain inspection
![LLM prompt chains](./screenshot-llm-chains.png)

### Domain model
![Domain model](./screenshot-domain-model.png)

## Live demo

[humor-admin-panel-one.vercel.app](https://humor-admin-panel-f13e.vercel.app)

Superadmin routes require credentials; the public login page shows the
Supabase auth flow.

## Running locally

```bash
git clone https://github.com/JiaLiu2026/Humor-admin-panel.git
cd Humor-admin-panel
npm install
```

Create `.env.local` with your Supabase project credentials:

```
NEXT_PUBLIC_SUPABASE_URL=...
NEXT_PUBLIC_SUPABASE_ANON_KEY=...
```

Run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

## Project context

Built during a Columbia University summer studio course that ran in
startup format. Subteams owned distinct slices of the product:

- **Product team** - features, UX, roadmap
- **Data team** - scraping, dataset curation, generative-AI prompt pipelines
- **Infrastructure team** (my team) - auth, deployment, data model, developer tooling

I owned the authentication and protected-routing layer described in
the Architecture section above. Other components in `app/` and
`components/` are collaborative work with the rest of the
infrastructure subteam.

## License

MIT

## Author

Jia L Liu - Columbia University, Computer Science '26.
