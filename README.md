# SplitLab — A/B Testing & Statistical Analysis Console

SplitLab is a browser-based, zero-backend console that covers the full lifecycle of an A/B (or A/B/n) experiment: from sample size calculation (Design), data intake and automatic test selection (Measure), to a final p-value verdict displayed on an interactive dial and Bayesian probability-to-beat-control calculations (Decide).

## 🚀 Features

- **Step 1: Design the Test:** Sample size and power calculator based on baseline conversion rate and Minimum Detectable Effect (MDE). Generates traffic recommendations and experiment runtime estimates, complete with a dynamic power curve chart showing sample size tradeoffs.
- **Step 2: Load Data:** Three modes to load your data:
  - Conversion rates (proportions)
  - Continuous metrics (means, standard deviations)
  - CSV upload of raw per-user records with automatic header mapping and data-type/test detection.
- **Step 3: Decide (Results):** Automatically runs a two-proportion z-test or Welch's t-test. Renders the significance verdict on an animated semicircular dial, alongside sampling distribution overlaps and rate/mean comparisons. Also provides a CSV export for a permanent decision log.
- **Step 4: Bayesian View:** Beta-Binomial conjugate posterior simulator using 20,000-draw Monte Carlo sampling to compute $P(B > A)$ and expected loss.
- **Step 5: History:** Persistent local log (`localStorage`) to record and review past experiment runs client-side.
- **Step 6: Method Notes:** A built-in reference containing the mathematical formulas and definitions used.

---

## 🛠️ Tech Stack

- **Core:** HTML5 and Vanilla JavaScript (ES2017+).
- **Styling:** Custom CSS Properties (variables) utilizing a cohesive, premium dark-mode theme.
- **Typography:** Display headings in *Fraunces* (serif), body in *Inter* (sans-serif), and stats/numbers in *JetBrains Mono* (monospace).
- **Visualization:** [Chart.js v4](https://www.chartjs.org/) for canvas-based distributions and bar charts.
- **Parsing:** [PapaParse v5](https://www.papaparse.com/) for fast, client-side CSV processing.
- **Dependencies:** Google Fonts & CDN-linked assets (no build steps, bundlers, or compilers needed).

---

## 💻 Local Execution

You can run SplitLab locally by opening `index.html` directly in any web browser (`file://` protocol) or serving it via a local web server:

```bash
# Serves the directory on http://localhost:8000
python -m http.server 8000
```

---

## 🌐 Free Deployment Options

Since SplitLab is fully client-side and requires zero server-side compilation, you can deploy it in seconds on any static hosting platform:

- **Netlify Drop:** Drag and drop the folder containing `index.html` directly onto [netlify.com/drop](https://app.netlify.com/drop) to get a live URL.
- **Vercel CLI:** Run `npx vercel` inside the folder and follow the prompts to deploy.
- **GitHub Pages:** Create a repository, push `index.html`, and activate Pages under **Settings → Pages**.
- **Cloudflare Pages:** Connect your GitHub repo to Cloudflare Pages for automatic deployments.
