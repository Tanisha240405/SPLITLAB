# SplitLab — A/B Testing & Statistical Analysis Console

SplitLab is a browser-based, zero-backend experimentation console that covers the full lifecycle of an A/B (or A/B/n) experiment: from sample size calculation (Design), data intake and automatic test selection (Measure), to a final p-value verdict displayed on an interactive dial and Bayesian probability-to-beat-control calculations (Decide).

It features a premium dark-mode theme, smooth animations, and a branded intro sequence.

---

## 🚀 Features

- **💥 Intro Splash Screen:** A polished, branded loading animation that plays once per session (gated via `sessionStorage` and respecting `prefers-reduced-motion`) depicting a symmetrical A/B traffic split, with an instant skip option.
- **Step 1: Design the Test:** Sample size and power calculator based on baseline conversion rate and Minimum Detectable Effect (MDE). Generates traffic recommendations and experiment runtime estimates, complete with a dynamic power curve chart showing sample size tradeoffs.
- **Step 2: Load Data:** Three modes to load your data:
  * Conversion rates (proportions)
  * Continuous metrics (means, standard deviations)
  * CSV upload of raw per-user records with automatic header mapping and data-type/test detection.
- **Step 3: Decide (Results & Significance):** Automatically runs a two-proportion z-test or Welch's t-test. Renders the significance verdict on an animated semicircular dial, alongside sampling distribution overlaps and rate/mean comparisons. Also provides a CSV export for a permanent decision log.
- **Step 4: Bayesian View:** Beta-Binomial conjugate posterior simulator using 20,000-draw Monte Carlo sampling to compute $P(B > A)$ and expected loss.
- **Step 5: History:** Persistent local log (`localStorage`) to record and review past experiment runs client-side.
  * **Benjamini-Hochberg (FDR) Correction:** Apply False Discovery Rate control across multiple historical runs with a single toggle.
- **Step 6: Advanced Tools:**
  * **Pre-registration Lock:** Commit your test design parameter target sample sizes to local storage and track data collection progress live via a custom progress bar.
  * **Sample Ratio Mismatch (SRM) Check:** Computes a chi-square goodness-of-fit check on observed vs. expected split ratios, highlighting issues if $p < 0.01$.
  * **Test Health Checklist:** Dynamically verifies data loading, sample size target, SRM status, and minimum run duration (7+ days).
  * **Decision Memo (.md):** Automatically generates and downloads a structured markdown report summarizing recommendations and data quality analysis.
  * **State Sharing Links:** Generates a base64-serialized URL hash containing current inputs, letting you share the exact dashboard configuration via a single link.
- **Step 7: Method Notes:** A built-in reference containing the mathematical formulas and definitions used.

---

## 🛠️ Tech Stack

- **Core:** HTML5 and Vanilla JavaScript (ES2017+).
- **Styling:** Custom CSS Properties utilizing a cohesive, premium dark-mode theme (`#1C1D26` / `#FFAC88` / `#FFC695`).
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

## 🌐 Deployment (GitHub Pages)

Since SplitLab is fully client-side and requires zero server-side compilation, you can host it for free on GitHub Pages:

1. Push the code to a GitHub repository:
   ```bash
   git init
   git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
   git add .
   git commit -m "Initialize SplitLab"
   git branch -M main
   git push -u origin main
   ```
2. On GitHub, navigate to **Settings → Pages**.
3. Under **Build and deployment**, set Source to **Deploy from a branch**.
4. Select `main` branch and `/ (root)` folder, then click **Save**.
5. Your live app URL will be available in about a minute at `https://YOUR_USERNAME.github.io/YOUR_REPO_NAME/`.
