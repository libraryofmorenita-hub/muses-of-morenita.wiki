# Architecture

## Stack

Static HTML/CSS/JS pages, no build step, no framework. [Supabase](https://supabase.com) (Postgres + Auth + Storage) is the entire backend — every page talks to it directly over the Supabase JS client, loaded from a CDN. Fonts via Google Fonts (Cormorant Garamond for display, Inter for body, across the whole platform). Deployed via GitHub Pages, straight from this repo's `main` branch.

## Shared app shell

`shared/app-shell.js` is loaded by every page (`<script src=".../shared/app-shell.js">`, after the Supabase CDN tag) and provides:

- `sb` — the one Supabase client, so the URL and anon key exist in exactly one place.
- `esc(str)` — HTML-escaping for any database text going into `innerHTML`.
- `requireAuth(loginPath)` — server-verified auth guard (`sb.auth.getUser()`, never `getSession()` alone), redirects if there's no session.
- `getProfileByHandle(handle)` / `currentHandle(fallback)` — the multi-tenant resolution described below.

It's a classic script, not an ES module — the app relies on inline `onclick="..."` handlers throughout, which need these in global scope.

## Multi-tenancy

Every Muse has a `profiles` row with a unique `handle` (auto-generated on signup, slugified from their email). The public portfolio template (`app/amelia-arabe-portfolio.html`) resolves whose portfolio to render via `?u=<handle>` in the URL, defaulting to `amelia-arabe` when it's absent — so every link that predates multi-tenancy still resolves to Amelia's own page unchanged. The same convention threads through the detail templates (`templates/case-study.html`, `templates/collection.html`, `templates/artwork.html`) and the pinboard (`app/board.html`).

Career toggles, projects, art collections/artworks, social links, and service listings are all owned by a `user_id` foreign key into `profiles`, with row-level security scoping every table to `auth.uid() = user_id` for writes, and public `select` for what's meant to be visible on a live portfolio.

## Client portal

A Muse can track their own clients' projects (`client_contacts` → `client_projects` → `project_milestones` / `project_updates`, all owner-scoped RLS) from their dashboard. A client reads their project's status through a private, unguessable link (`portal.html?token=<uuid>`) — no account, no password. The read path is a single `SECURITY DEFINER` Postgres function, `get_portal_project(token)`, that returns only the one project a token names; the base tables are never queried directly by an unauthenticated caller.

## The pinboard

`app/board.html` is one editor with two visual templates (`?template=bulletin|archive`) — a pan/zoom corkboard and a static archive-stack surface, sharing one `board_items` table (a `template` column distinguishes rows) and one sub-editor (`app/card-designer.html`). Editing requires being signed in as the board's actual owner — there's no shared password gate.

## Key tables

| Table | Purpose |
|---|---|
| `profiles` | One row per Muse — handle, display name, bio, contact info |
| `career_toggles` / `projects` | The discipline categories a Muse's portfolio is organized into, and the work under each |
| `art_collections` / `artworks` | Fine Art specifically — collections group artworks |
| `social_links` | Rendered into the portfolio's sidebar and contact page |
| `service_accordions` / `service_items` | The Services page's offering structure |
| `custom_domains` | Paid add-on — a Muse's own domain pointed at their portfolio |
| `archive_products` | Listings in the shared Archive marketplace |
| `client_contacts` / `client_projects` / `project_milestones` / `project_updates` | The client-tracking feature described above |
| `board_items` | The pinboard, both templates |
