# Stanford CS — Self-Study Roadmap

A single-page web app to track your progress through the Stanford-level CS curriculum.

## Features

- **One idea per screen** — each route answers a single question
- **Progress persistence** — saves to `localStorage`, survives reloads
- **Segmented filters** — All / Active / Completed per tier
- **Role-based color** — cobalt for action, green for completion, amber for attention, terracotta for failure
- **Typography as structure** — exactly four sizes: Display, Title, Body, Caption

## Deploy

This is a single `index.html` file. Zero build step.

### Option 1 — Vercel / Netlify (drag & drop)

1. Drag the folder onto [vercel.com/new](https://vercel.com/new) or [app.netlify.com/drop](https://app.netlify.com/drop).
2. Done.

### Option 2 — GitHub Pages

```bash
git init
git add .
git commit -m "Stanford roadmap"
git branch -M main
git remote add origin git@github.com:YOUR_USER/stanford-roadmap.git
git push -u origin main
```

Then in the repo settings → Pages → deploy from `main` / root.

### Option 3 — Cloudflare Pages

```bash
npx wrangler pages deploy . --project-name=stanford-roadmap
```

### Option 4 — Local only

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Data

All progress lives in your browser's `localStorage` under the key `stanford-roadmap-v1`. Clear it from DevTools → Application → Local Storage if you want a fresh start.

## Customizing the curriculum

Open `index.html` and edit the `ROADMAP` array near the top of the `<script type="module">` block. Each tier has sections, each section has items. Items have an `id`, `type` (course / book / video / project / topic), `title`, optional `note`, and optional `link`.
