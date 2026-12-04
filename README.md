# justresults.no — homepage

Source code of [justresults.no](https://justresults.no/), the editorial homepage of **just Results Consulting a.s.** (Leif Næss).
A Svelte 5 + TypeScript + Vite single-page application — built for human readers and for the growing share of visitors who arrive via LLM agents rather than search.

## About just Results

just Results is an Agentic-AI practice for Norwegian pentahelix clients — startups, SMEs, enterprises, universities and government in process, energy and manufacturing. Three productised systems carry the work:

- **Practice Cockpit** — operating substrate for solo operators and small teams
- **Pocket Polymath** — personal AI answering assistant with verified live web search
- **CatalyzeAI** — on-premises innovation engine for process, energy and manufacturing SMEs

Each product has its own overview at [justresults.no](https://justresults.no/).

## Tech

- **Svelte 5** with runes (`$state`, `$derived`, `$effect`, `$props`) — no stores, no legacy `$:`
- **TypeScript** + **Vite**
- **Vitest** + **@testing-library/svelte** under **jsdom**
- Self-hosted typography: **Fraunces Variable** (display) + **IBM Plex Sans** (body) via `@fontsource`
- Native `<dialog>` element for the brief lightbox, with `history.pushState`-based iOS back-swipe dismissal
- Hosted on **Cloudflare Pages**, auto-deployed from `main`

## Commands

```
npm run dev          # Vite dev server with HMR (bound to 0.0.0.0 for LAN access)
npm run build        # Production build → dist/
npm run preview      # Serve the production build locally
npm run check        # THE gate: typecheck + test + build (what CI runs)
npm run typecheck    # svelte-check + tsc
npm run test         # vitest run
npm run test:watch   # vitest watch
```

Single-file test runs: `npx vitest run src/lib/BriefDialog.test.ts`

## Project layout

```
index.html                 # Static <head>: title, meta, CSP, JSON-LD, OG tags
public/
  llms.txt                 # Plain-markdown summary for LLM crawlers
  robots.txt               # Explicit allow for GPTBot / ClaudeBot / PerplexityBot / …
  briefs/                  # PNG system overviews (+ older tech_stack_*/TechStack_CV, unreferenced)
  cv/leif_naess_cv.pdf     # One-page CV (no email address), linked from the CV button
src/
  main.ts                  # Entry — mounts App.svelte, imports fonts + app.css
  App.svelte               # Editorial shell: nav, <main>, hero, sections
  app.css                  # Design tokens, typography, section stagger animation
  lib/
    ProjectList.svelte     # Expandable project table (centerpiece)
    ContactForm.svelte     # Underlined editorial fields + "how we work" lead-in
    About.svelte           # Firm description + TechStack button and CV PDF link
    techstack.md           # Claude Code operating narrative, shown above the TechStack image
    assets/tech_stack.png  # TechStack image, imported so Vite content-hashes its URL: swap the
                           # file in place and visitors get it at once (public/ PNGs cache for 4h)
    BriefDialog.svelte     # Native <dialog> lightbox for brief PNGs, with optional intro copy
    briefDialog.svelte.ts  # Shared state + preload helper
    data/projects.ts       # Project data
  *.test.ts                # Vitest specs live alongside the code they test
```

## Design system

**Palette** (dark theme is canonical; a light variant exists under `prefers-color-scheme`):

- `--bg` `#1e2a4a` — deep navy
- `--text` `#d4c5a0` — warm parchment body
- `--text-h` `#f0e6c8` — headings
- `--accent` `#e8d5a3` — light gold; used for hairline rules, section numbers, focus states, CTAs

**Typography**
- Display: Fraunces Variable, `font-variation-settings: 'SOFT' 0, 'WONK' 0, 'opsz' 144`
- Body / UI: IBM Plex Sans 400/500/600
- Section titles, numerals (I–IV), and input labels use small-caps-style tracking for an editorial register

**Layout**
- Two-column editorial hero with founder card + positioning copy
- Projects table as the centerpiece; all rows expandable to reveal tech stack; featured rows also expose a System overview button
- Contact form uses underline-only fields, no boxes
- All sections (`main > section`) fade + rise on initial load with a 100 ms stagger; disabled under `prefers-reduced-motion: reduce`

## Agent-era discoverability

The site is built assuming LLM agents (ChatGPT browsing, Claude, Perplexity, Google AI Overviews) are first-class visitors alongside humans. Supporting pieces:

- **Two JSON-LD blocks** in `index.html` — `ProfessionalService` for the firm (with `serviceType`, `knowsAbout`, `areaServed`) and `Person` for the founder (credentials, expertise)
- **`public/llms.txt`** — markdown summary following the emerging convention, so crawlers that respect it can skip DOM rendering entirely
- **`public/robots.txt`** — explicitly names `GPTBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`, `CCBot` so the allow-list is unambiguous
- **Open Graph + traditional meta** still present — when an agent cites the site, chat UIs render the card

Note: this is a client-rendered SPA. Agents that execute JavaScript read the hydrated DOM; agents that don't fall back to `index.html` + JSON-LD + `llms.txt`, which is why the load-bearing facts are duplicated in the static head.

## Security posture

The site is a static SPA with no backend, no database, and no user-generated content. The attack surface is correspondingly small.

**In-code defences**
- **Content-Security-Policy** via meta tag in `index.html`: `default-src 'self'; script-src 'self' https://analytics.justresults.no; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' data:; connect-src 'self' ws: wss: https://analytics.justresults.no; object-src 'none'; base-uri 'self'; frame-ancestors 'none'`
- **`referrer-policy: strict-origin-when-cross-origin`** meta tag
- **No `{@html ...}` of user input** — Svelte's default auto-escaping covers XSS; the one `{@html}` site (markdown rendered from a checked-in file) is build-time content under version control
- **No LLM calls** from the site → no prompt-injection surface
- **`public/404.html`** — Cloudflare Pages serves `index.html` with HTTP 200 for every unmatched path when the build output has no `404.html`, so `/wp-login.php`, `/.env` and `/.git/config` all answered 200 with the full app shell and a scanner never learned a path was invalid. The page ships a real 404. It is served to scanners far more often than to people, so it loads no stylesheet, font, bundle or analytics beacon — one request, and bot probes stay out of Plausible. Enforced by `src/notfound.test.ts`.

**Expected from the production host** (set as HTTP headers at the edge)
- `Content-Security-Policy` — same policy as above, plus `upgrade-insecure-requests`
- `Strict-Transport-Security: max-age=31536000; includeSubDomains; preload`
- `X-Content-Type-Options: nosniff`
- `X-Frame-Options: DENY` (or equivalent via CSP `frame-ancestors`)
- `Permissions-Policy` — a conservative default disabling camera/microphone/geolocation

**Open items**
- Contact form currently only flips a client-side `submitted` flag. When wired to a real endpoint, add: honeypot field, rate limiting, and Cloudflare Turnstile (or equivalent).
- `LinkedIn` → add to the `Person` JSON-LD `sameAs` array once the founder profile refresh is published.
- Run `npm audit` before each release.

## Workflow — Strict TDD

This project uses strict test-driven development. For every new feature:

1. **Write a failing test first** — run it to confirm red.
2. **Iterate on the spec** before touching implementation.
3. **Implement minimally** — just enough to go green.
4. **Refactor** while keeping tests green.

Tests live next to source as `*.test.ts`. File-level specs (`src/seo.test.ts`, `src/motion.test.ts`, `src/shell.test.ts`) assert static-file and shell-level invariants; component specs cover rendering and interaction.

## Dev server on the LAN

`vite.config.ts` sets `server.host: true` so the dev server binds to `0.0.0.0` and can be reached from other devices on the LAN (useful for testing on a phone). Default port is 5173; `strictPort: true` prevents silent fallback.

## License

[MIT](LICENSE) — Copyright (c) 2026 Leif Næss / just Results Consulting a.s.
