# Development

## Running it locally

No build step, no install. Serve the repo root with any static file server — a real server, not `file://`, since pages load `shared/app-shell.js` by relative path:

```
python3 -m http.server 8000
```

Then open `http://localhost:8000/app/muses-of-morenita-site.html` for the platform, or `http://localhost:8000/app/amelia-arabe-portfolio.html` for the live portfolio. Everything talks to the real, live Supabase project — there's no local/mock backend.

## Layout

```
app/
  muses-of-morenita-site.html   The platform's public marketing/directory SPA (hash-routed).
  amelia-arabe-portfolio.html   The live portfolio template — see Architecture for the ?u=<handle> convention.
  dashboard.html                Auth-gated member dashboard — profile, career toggles, projects, Fine Art,
                                 services, links, products, Studio (client tracking), domain.
  board.html                    The pinboard (?template=bulletin|archive).
  card-designer.html            The pinboard's item sub-editor.
  templates/
    case-study.html               One shared case-study template, parameterized by ?from=<role>.
    collection.html / artwork.html  Fine Art's collection → artwork pair.
portal.html          Client-facing, read-only project status page (?token=<uuid>).
job-tracker.html     Amelia's own job-application pipeline tracker.
shared/
  app-shell.js        The one Supabase client + esc()/requireAuth()/getProfileByHandle() — see Architecture.
supabase/
  schema.sql            Kept in sync with the live database — see its header for exceptions.
legal/                 Privacy policy, terms of service, cookie notice (PDFs).
404.html              GitHub Pages' 404 handler.
```

## Conventions worth knowing before you touch something

- **No `esc()` around database text = a bug.** Every render function that puts a title, bio, tag, or similar into `innerHTML` needs to escape it first. The shared helper is `esc()` from `shared/app-shell.js`.
- **Auth checks always use `sb.auth.getUser()`**, never `getSession()` alone — the former asks Supabase to verify the session server-side, the latter only reads the locally-stored JWT.
- **RLS is the real access boundary**, not client-side gates. If you're adding a table, follow the existing pattern: `auth.uid() = user_id` for writes, public `select` for whatever should be visible on a live portfolio. Don't add a `using(true)` policy as a shortcut — that's exactly the pattern this codebase spent real effort removing.
- **Image URLs are either an external `https://` link or a path relative to the repo root** (`resolveImageUrl()` in the detail templates handles both) — there's no dedicated CDN.
