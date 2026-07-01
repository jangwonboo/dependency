# Strategy House — Radial Network of Initiatives

Interactive radial network diagram of 39 strategic initiatives, placed on three concentric rings
by time horizon (short = inner, mid = middle, long = outer) and connected by cross-initiative
dependency links. Built as a single self-contained HTML file (D3 via CDN) — no server, no build
step, no database.

## Files

| File | Purpose |
|------|---------|
| `index.html` | The diagram + data table. This is the only file needed to run. |
| `initiatives_nodes.csv` | Node data: `code, initiative, horizon`. For reference / Flourish import. |
| `initiatives_deps.csv` | Dependency links: `source, target`. For reference / Flourish import. |

The data table is rendered *inside* `index.html` from JavaScript arrays (`NODES`, `HZ`, `DEPS`) —
the CSVs are exports for convenience, not runtime dependencies. Opening `index.html` shows both the
diagram and the table.

## Run locally

Just open `index.html` in any modern browser. (Optional local server:
`python3 -m http.server` then visit `http://localhost:8000`.)

## Deploy to GitHub Pages

1. Create a new GitHub repository and upload these files (keep `index.html` at the repo root).
2. Repo **Settings → Pages → Build and deployment → Source: Deploy from a branch**.
3. Select branch `main` (folder `/root`), Save.
4. Wait ~1 min, then open `https://<your-username>.github.io/<repo-name>/`.

## Deploy to Vercel

**Option A — CLI**
```bash
npm i -g vercel
cd deploy
vercel          # follow prompts to link/create a project
vercel --prod   # production deploy
```

**Option B — GitHub integration**
1. Push this folder to a GitHub repo.
2. In Vercel: **Add New → Project → Import** the repo.
3. Framework preset: **Other** (static). Root directory: the folder containing `index.html`.
4. Deploy. Every future `git push` redeploys automatically. HTTPS + custom domains supported.

No build command or output directory settings are required — it is a plain static site.

## Editing the data

The in-page **"Edit data ▸"** panel lets you change codes, initiatives, horizons, and dependencies
live, and **"Export CSV"** downloads your changes. These edits are **session-only** — they are not
saved back to the server and reset on refresh.

To make edits permanent in the deployed site, edit the data arrays near the top of the `<script>`
in `index.html`:

- `NODES` — `["code","initiative label"]`
- `HZ` — `{ "code": "short" | "mid" | "long" }` (controls color and which ring)
- `DEPS` — `["source","target"]` dependency pairs

Then re-upload / re-deploy. (Alternatively, edit in the browser, Export CSV, and paste the values
back into these arrays.)

## Notes

- Colors are by time horizon: short = light blue `#22A3DF`, mid = light grey `#C3CDD4`,
  long = dark grey `#5B6B76`.
- Hover a node to trace its links; the tooltip shows `Dependency: …` (merged in/out, deduped).
- Scroll to zoom, drag to pan. Click a node to isolate its chain; click empty space to reset.
