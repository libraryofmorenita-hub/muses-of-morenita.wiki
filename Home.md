# Muses of Morenita

A portfolio and creative-business platform for multi-hyphenate creatives — built by Amelia Arabe as the flagship product of [Morenita Technology](https://github.com/libraryofmorenita-hub).

**Live site:** https://libraryofmorenita-hub.github.io/muses-of-morenita/
**Amelia's own portfolio:** https://libraryofmorenita-hub.github.io/muses-of-morenita/app/amelia-arabe-portfolio.html

## What this is

Muses of Morenita lets a creative ("a Muse") build a public portfolio across multiple career disciplines at once — engineering, hardware, visual, music, fine art, whatever applies — track their own client work, and eventually list products in a shared Archive. Amelia's own portfolio is the first real, live instance of it.

## Wiki pages

- **[Architecture](Architecture)** — stack, data model, how multi-tenancy actually works
- **[Development](Development)** — running this locally, file layout, where things live

## Quick facts

- No build step. Every page is a self-contained HTML/CSS/JS file — open it directly, or serve the directory with any static file server.
- [Supabase](https://supabase.com) (Postgres + Auth + Storage) is the only backend. No server of its own.
- Deployed via GitHub Pages directly from this repo's `main` branch, root path.
