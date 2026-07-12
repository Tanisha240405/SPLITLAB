# Tech Stack & Deployment Guide
## SplitLab — A/B Testing & Statistical Analysis Console

Copy-paste reference for what this project is built with, why, and exactly how to get it live for free.

---

## 1. Stack at a glance

| Layer | Choice | Why |
|---|---|---|
| Structure | Single static `index.html` | Zero build step, zero server, deploys to literally any static host in one drag-and-drop |
| Styling | Plain CSS (custom properties / CSS variables) | No CSS framework dependency, no build tooling (no Tailwind compiler, no PostCSS) — keeps the file self-contained |
| Interactivity | Vanilla JavaScript (ES2017+) | No framework runtime to ship, no bundler needed, fully auditable statistics code |
| Charts | Chart.js v4 (via CDN) | Free, no API key, renders canvas charts client-side, small footprint |
| CSV parsing | PapaParse v5 (via CDN) | Robust CSV parsing including headers/type inference, purely client-side |
| Fonts | Google Fonts (Fraunces, Inter, JetBrains Mono) | Free, CDN-hosted, no license cost |
| Statistics engine | Hand-implemented in vanilla JS (no library) | erf/normal CDF, inverse normal CDF (Acklam's algorithm), incomplete beta (t-distribution), Lanczos ln-gamma, Marsaglia–Tsang gamma/beta sampling for the Bayesian model — fully auditable, zero dependency risk |
| Persistence | Browser `localStorage` | No database required for v1; experiment history persists per-browser |
| Hosting | Any static host (see §3) | This is a plain HTML/CSS/JS site — no server-side code at all |

**There is no backend, no database, and no build pipeline in v1.** This is intentional: it removes every paid-tier risk (no server cold starts, no database quota, no API rate limits) and makes deployment a single-file upload.

---

## 2. Project structure

```
splitlab/
├── index.html      # the entire application: markup, styles, and all JS
├── PRD.md          # product requirements document
├── TECH_STACK.md   # this file
└── README.md       # quick-start + deployment steps
```

Everything the app needs is inside `index.html`. The only external calls at runtime are to CDN URLs for fonts, Chart.js, and PapaParse — all of which are optional in the sense that the core statistical calculators still work if a CDN is briefly unavailable (only charts/CSV upload would degrade).

---

## 3. Deployment — pick any one of these (all free)

### Option A: Netlify (drag-and-drop, fastest)
1. Go to https://app.netlify.com/drop
2. Drag the `splitlab` folder (or just `index.html`) onto the page.
3. Netlify gives you a live URL immediately (e.g., `random-name-123.netlify.app`).
4. Optional: claim a nicer subdomain for free under Site settings → Domain management.

### Option B: Vercel
1. Create a free account at https://vercel.com
2. Install the CLI: `npm i -g vercel` (or use the dashboard's "Add New Project" → "Import" and upload the folder as a Git repo).
3. From inside the `splitlab` folder: `vercel` → follow prompts → accept defaults (no framework/build command needed).
4. Vercel deploys and gives you a live URL.

### Option C: GitHub Pages (good if you already use GitHub for your portfolio)
1. Create a new GitHub repo, e.g. `splitlab`.
2. Push `index.html` (and the docs) to the repo's default branch.
3. Repo → Settings → Pages → Source: "Deploy from a branch" → Branch: `main` / root.
4. Your site is live at `https://<your-username>.github.io/splitlab/`.

### Option D: Cloudflare Pages
1. Free account at https://pages.cloudflare.com
2. "Create a project" → connect the GitHub repo (or direct upload) → no build command, output directory `/`.
3. Deploys to a `*.pages.dev` URL with free CDN + HTTPS.

All four options are permanently free for a static site at this scale (no server compute, no database). Pick GitHub Pages or Vercel if you want the deploy tied to a repo you can also link from your resume/portfolio.

---

## 4. Local development / testing before deploy

No install step is required — this is plain HTML/CSS/JS.

```bash
# from inside the splitlab folder
python3 -m http.server 8000
# then open http://localhost:8000 in a browser
```

Or simply double-click `index.html` to open it directly from the filesystem (everything works from `file://` except the CDN assets, which need any internet connection to load once).

---

## 5. Validation checklist (do this once before relying on results)

Since the statistics are hand-implemented rather than pulled from a library, spot-check the engine against a trusted reference before using it for a real decision:

1. Pick a known example (many stats textbooks/online calculators publish worked two-proportion z-test and t-test examples).
2. Enter the same inputs into SplitLab's Data tab.
3. Compare the z/t-statistic and p-value SplitLab reports against the reference to ~3 decimal places.
4. Optional: cross-check independently with Python:
   ```python
   from scipy import stats
   # two-proportion z-test equivalent check
   import numpy as np
   count = np.array([convA, convB]); nobs = np.array([visA, visB])
   from statsmodels.stats.proportion import proportions_ztest
   z, p = proportions_ztest(count, nobs)
   print(z, p)
   ```
   (Requires `pip install statsmodels scipy numpy --break-system-packages` if run in a sandboxed environment.)

---

## 6. Optional upgrade path (only if you outgrow the static version)

The PRD explicitly scopes v1 as backend-free. If a later need comes up (shared team history, larger CSV files than a browser should hold, scheduled/recurring experiment tracking), layer in **without a rewrite**:

| Need | Add | Free tier |
|---|---|---|
| Shared/multi-device history | Supabase (Postgres + REST API) | Yes, generous free tier |
| Custom backend logic (e.g., server-side validation, auth) | FastAPI (Python) or Express (Node) | Deploy free on Render or Railway's free tier |
| Static hosting for the frontend once a backend exists | Keep using Vercel/Netlify — they proxy API calls fine | Yes |
| Auth (if multi-user needed) | Supabase Auth or Clerk (free tier) | Yes |

To integrate: replace the `localStorage` calls in the `History` section of `index.html` with `fetch()` calls to your new API; everything else (the statistics engine, charts, UI) is unaffected because it has no coupling to the storage layer.

---

## 7. Dependencies reference (exact CDN URLs used)

```html
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.4/dist/chart.umd.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/papaparse@5.4.1/papaparse.min.js"></script>
```

No API keys, no signup, no rate limits for any of the above at this scale of usage (jsDelivr and Google Fonts are both free public CDNs).

---

## 8. Browser storage note

The app uses `localStorage` (not `sessionStorage` or cookies) to persist the experiment history tab across page reloads. This is standard browser storage available in any deployment target above — no server-side session handling needed. Clearing site data/cache in the browser will clear the history; the CSV export feature exists specifically as a durable, portable alternative for anything you want to keep long-term.

---

## 9. Security & privacy notes

- No analytics, tracking scripts, or third-party data collection are included.
- No data (manual entries, CSV uploads, or computed results) is ever transmitted to any server — everything runs and stays in the visitor's browser.
- If deployed publicly, the only thing served is static HTML/CSS/JS — there is no attack surface for SQL injection, auth bypass, etc., since there is no backend or database.
