# Product Requirements Document
## SplitLab — A/B Testing & Statistical Analysis Console

**Version:** 1.0
**Status:** Ready to build / already implemented (v1 shipped as `index.html`)
**Owner:** You
**Purpose of this document:** a single, self-contained spec you can hand to yourself, a teammate, or an interviewer. It describes what the product is, why it exists, exactly what it does, and how success is measured — so it can be built, extended, or discussed in one pass without improvising missing details.

---

## 1. Summary

SplitLab is a browser-based console that takes an A/B (or A/B/n) experiment through its full lifecycle:

1. **Design** — estimate the sample size and runtime needed to detect a meaningful effect, before launching.
2. **Measure** — bring in real or synthetic experiment data (manual counts, a generated dataset, or a CSV of raw rows).
3. **Decide** — run the statistically correct test automatically, read a plain-language verdict off a confidence dial, inspect the distributions, and log the decision to a permanent history.

It directly demonstrates the skills called out in a typical Data/Product Analyst JD: **hypothesis testing, sample size estimation, and A/B testing**, plus adjacent skills (Bayesian inference, effect size, multiple-comparison correction, experiment documentation) that reviewers look for beyond the JD's exact wording.

This is built as a **single static web app** — no backend, no database, no signup — so it can be deployed to any free static host in minutes and put straight into a portfolio or resume link.

---

## 2. Problem statement

Analysts are frequently asked to "run the A/B test" without a consistent, defensible process end-to-end. Common failure modes this product addresses:

- Tests launched without a pre-registered sample size, leading to underpowered or wastefully oversized experiments.
- Wrong test selected for the data type (e.g., a t-test used on conversion data, or vice versa).
- Statistical significance treated as the only signal, ignoring effect size, confidence intervals, and practical significance.
- Repeated "peeking" at results inflating false-positive rates.
- No durable record of what was tested, when, and what was decided.
- A single p-value framework, when a Bayesian "probability B beats A" framing is often more decision-useful to non-technical stakeholders.

---

## 3. Goals

| # | Goal | Metric of success |
|---|------|--------------------|
| G1 | Let a user plan a correctly powered experiment | Sample size calculator returns results matching standard statistical formulas (validated against known reference values) |
| G2 | Let a user run the statistically correct test on their data automatically | Test auto-selected by data type (binary → z-test, continuous → Welch's t-test) with zero manual test selection required |
| G3 | Make the result immediately interpretable to a non-statistician | A verdict ("Significant" / "Not significant" / "Marginal") is visible within one glance, backed by exact numbers on request |
| G4 | Support real data, not just toy numbers | CSV upload path parses arbitrary raw per-row exports and computes descriptive stats + the correct test automatically |
| G5 | Be deployable for free, in minutes, by anyone | Zero backend, zero paid dependency, deployable as a static site to Netlify/Vercel/GitHub Pages/Cloudflare Pages |
| G6 | Demonstrate breadth beyond the JD's literal wording | Bayesian inference, Bonferroni correction, Cohen's d, and peeking-risk guidance included as differentiators |

### Non-goals (out of scope for v1)

- User accounts, authentication, or multi-user collaboration.
- Server-side storage of experiment data (all computation and storage is local to the browser).
- Real-time integration with live product analytics tools (Segment, Amplitude, GA4, etc.) — CSV export/import is the integration point for v1.
- Sequential/always-valid testing math (mentioned as a caution, not implemented as a full alternative test).
- ANOVA / multi-variant omnibus testing (v1 supports pairwise A/B comparisons; the sample-size planner supports A/B/n planning).

---

## 4. Target users & use cases

**Primary persona: Data/Product/Growth Analyst (you).**
Use cases:
- Portfolio project demonstrating hypothesis testing, sample size estimation, and A/B testing competency to a hiring manager.
- A genuinely reusable personal tool: paste in real experiment numbers from any product and get a fast, correct read.
- Interview talking piece: can walk through the statistical reasoning live using the "Method Notes" tab.

**Secondary persona: A small team or solo founder** running lightweight experiments (landing page copy, pricing, email subject lines) without access to a a full experimentation platform (Optimizely, LaunchDarkly, Statsig).

---

## 5. Functional requirements

### 5.1 Sample size & power calculator (Design tab)
- Inputs: baseline conversion rate (%), minimum detectable effect (relative % or absolute percentage points), significance level α (0.10 / 0.05 / 0.01), statistical power (0.80 / 0.90 / 0.95), number of variants (2–8), estimated daily traffic.
- Outputs: required sample size per variant, total sample size, estimated calendar days to reach it, and a chart of required sample size across a range of MDEs (illustrates the cost of detecting smaller effects).
- When variants > 2: a visible note that pairwise tests in the Results tab will use a Bonferroni-corrected significance threshold.
- All outputs recalculate live on every input change (no submit button).

### 5.2 Data input (Load Data tab)
Three interchangeable input modes, switchable at any time:
1. **Conversion (proportions):** manual entry of visitors and conversions for control (A) and variant (B).
2. **Continuous metric:** manual entry of n, mean, and standard deviation for A and B (for metrics like revenue per user, session duration, order size).
3. **CSV upload:** drag-and-drop or click-to-browse a `.csv` file containing raw per-user rows. User maps a **group column** and a **metric column** from detected headers. The app auto-detects whether the metric is binary (0/1 → treated as conversion) or continuous, computes descriptive statistics per group, and feeds them into the same engine as modes 1–2.
- A "Generate synthetic dataset" action produces plausible random experiment data instantly, for demos, testing, or when the user has no data on hand yet.
- CSV parsing and all statistics run **entirely client-side**; no file or row is ever transmitted anywhere.

### 5.3 Results & significance (Results tab)
- Automatically selects: **two-proportion z-test** for conversion data, **Welch's t-test** (unequal variance) for continuous data.
- Displays: test used, exact p-value, effect size (relative uplift % for proportions; absolute difference + Cohen's d for continuous), 95% confidence interval for the difference.
- **Confidence dial**: an animated semicircular gauge that sweeps to a needle position derived from the p-value, with a plain-language verdict (Highly significant / Statistically significant / Marginal / Not significant) and one sentence of guidance.
- Two charts: overlapping sampling distributions for A vs. B, and a bar comparison of rate/mean with 95% CI error bars.
- Full numeric summary table (sample sizes, point estimates, standard errors, test statistic, exact p-value).
- A standing caution about "peeking" (repeated interim checks inflating false-positive rate), shown on every results view.
- One-click **save to history** and **export as CSV report**.

### 5.4 Bayesian view (Bayesian tab)
- Applies to proportion (conversion) data only.
- User-adjustable Beta prior (default Beta(1,1), i.e., uninformative).
- Computes, via 20,000-draw Monte Carlo sampling in-browser: probability that B's true rate exceeds A's, and the expected loss (regret) of choosing B if that belief is wrong.
- Renders posterior density curves for A and B.

### 5.5 History (History tab)
- Every "saved" run is appended to a persistent local list (browser `localStorage`), surviving page refresh/reopen.
- Each entry: timestamp, test type, effect, p-value, CI, verdict badge.
- Individual entries deletable; full history clearable with a confirmation prompt.
- Data never leaves the browser — this is a personal lab notebook, not a shared database (documented explicitly in-app).

### 5.6 Method notes (Learn tab)
- Plain-language explanations with formulas for: two-proportion z-test, Welch's t-test, sample size formula, confidence intervals, Cohen's d, Bonferroni correction, and the Bayesian probability-to-beat-control framing.
- Purpose: lets the same tool double as a talking-points reference in an interview.

### 5.7 Overview / landing (Overview tab)
- Orientation page explaining the three-step workflow (Design → Measure → Decide) and the confidence dial concept.
- "Run demo experiment" button that generates synthetic data and shows the dial move immediately, so a first-time visitor (e.g., a recruiter) sees the product working within one click.

---

## 6. Non-functional requirements

- **Performance:** all calculations run in well under 100ms in-browser for realistic input sizes (CSV up to tens of thousands of rows); Monte Carlo Bayesian draw (20,000 iterations) completes in well under a second.
- **Privacy:** no network calls carry user-entered or uploaded data anywhere. The only external network requests are static asset CDNs (fonts, Chart.js, PapaParse) fetched once on load.
- **Portability:** single HTML file with CDN-linked dependencies — works from a local file, any static host, or embedded in another site.
- **Accessibility:** visible keyboard focus states on all inputs; `prefers-reduced-motion` respected (dial and page transitions disable animation); color contrast chosen against the dark theme for readability.
- **Responsiveness:** usable down to a ~375px-wide mobile viewport (sidebar collapses to a top bar layout).
- **Browser support:** current versions of Chrome, Firefox, Safari, Edge (uses standard ES2017+ JS features, SVG, and Canvas — no bleeding-edge APIs).

---

## 7. Visual design

- **Palette** (locked to the supplied brand swatch): background `#1C1D26`, card surface `#262838`, coral accent `#FFAC88`, peach accent `#FFC695`, neutral gray `#7C7777`, taupe `#AE9281`, slate `#4E5462`, hairline `#34364A`, high-contrast text `#F4EFE9`.
- **Typography:** Fraunces (serif display, used for headings and the dial verdict — gives the console an "instrument/lab notebook" feel rather than a generic SaaS look), Inter (body/UI), JetBrains Mono (all numeric values, inputs, and statistics — reinforces that these are exact, computed figures, not copy).
- **Signature element:** the **confidence dial** — a semicircular gauge whose needle sweeps and whose arc color shifts (gray → taupe → coral) as the underlying p-value moves from "no evidence" to "strong evidence." It is the one output every workflow in the tool converges on, echoing the idea that a hypothesis test's job is to move a needle from uncertainty to a decision.
- **Motion:** page-level fade/rise transitions between tabs, and a 1.1s eased sweep on the dial when a new result is computed. Deliberately restrained elsewhere — no scroll-jacking, no decorative animation unrelated to data.

---

## 8. Information architecture

```
Overview  →  Design the Test  →  Load Data  →  Results & Significance  →  Bayesian View  →  History  →  Method Notes
   00            01                  02                03                     04              05           06
```

Single-page app, tab-based navigation (no routing/URLs needed), state held in memory + `localStorage` for history only.

---

## 9. Data model (client-side only)

```
HistoryEntry {
  id: number            // timestamp-based unique id
  date: string           // human-readable local timestamp
  type: string           // "Two-proportion z-test" | "Welch's t-test"
  p: number               // exact p-value
  effect: string          // formatted effect/uplift label
  ci: string              // formatted confidence interval label
  verdict: string         // "Highly significant" | "Statistically significant" | "Marginal / inconclusive" | "Not significant"
}
```
Stored as a JSON array under `localStorage["splitlab_history"]`. No PII is ever collected; a CSV upload's raw rows are parsed in-memory and never persisted.

---

## 10. Statistical methodology (implementation reference)

- **Two-proportion z-test:** pooled proportion under H0, standard z-statistic, two-tailed p-value from the normal CDF (Abramowitz–Stegun `erf` approximation).
- **Welch's t-test:** unequal-variance t-statistic, Welch–Satterthwaite degrees of freedom, two-tailed p-value from the Student's t CDF (via the regularized incomplete beta function, Numerical Recipes continued-fraction implementation).
- **Sample size:** standard two-proportion power formula, `n = (z_α/2 + z_β)² · [p_A(1−p_A) + p_B(1−p_B)] / (p_B − p_A)²`, with z-critical values from an Acklam inverse-normal-CDF approximation.
- **Confidence intervals:** Wald-type 95% CI on the difference of proportions or means.
- **Effect size:** Cohen's d using pooled standard deviation, reported alongside the t-test.
- **Bonferroni correction:** noted and applied conceptually when variants > 2 (α divided by number of pairwise comparisons) — surfaced as guidance in the Design tab.
- **Bayesian model:** Beta-Binomial conjugate model; posterior draws via a Marsaglia–Tsang gamma sampler composed into a beta sampler, 20,000 Monte Carlo iterations for P(B>A) and expected loss.

All of the above are implemented from first principles in vanilla JavaScript with no statistical library dependency, so the math is fully auditable in the source file.

---

## 11. Success metrics (for the project itself)

- Functions correctly against at least 3 independently-verified reference calculations (e.g., cross-checked against Python `scipy.stats` or an online calculator) for the z-test, t-test, and sample size formula.
- Loads and is fully interactive on a free static host within the free tier's limits (no build step required).
- A first-time visitor can reach a significance verdict within 3 clicks from landing (Overview → Run demo experiment → dial moves).

---

## 12. Milestones (already largely complete in v1)

| Milestone | Contents | Status |
|---|---|---|
| M1 | Design tab: sample size & power calculator + chart | Done |
| M2 | Data tab: manual proportion + continuous input modes | Done |
| M3 | Results tab: z-test, t-test, confidence dial, charts, summary table | Done |
| M4 | CSV upload + column mapping + auto test-type detection | Done |
| M5 | Bayesian tab: Beta-Binomial posterior + Monte Carlo | Done |
| M6 | History (localStorage) + CSV export | Done |
| M7 | Method Notes reference content | Done |
| M8 | Visual design pass to brand palette + responsive/motion polish | Done |
| M9 (optional next) | Backend option for shareable/team history (see Tech Stack doc, "Optional upgrade path") | Not started |
| M10 (optional next) | Sequential testing (always-valid p-values) mode | Not started |

---

## 13. Risks & mitigations

| Risk | Mitigation |
|---|---|
| Self-implemented statistical formulas contain a subtle error | Validate against known reference values before relying on it for a real decision (see Tech Stack doc §"Validation checklist") |
| CDN dependency (Chart.js, PapaParse, Google Fonts) unavailable | Core statistical engine has zero dependency on these — only charts/CSV/fonts degrade, calculators still function |
| User treats a marginal/borderline p-value as a firm "ship it" | Verdict copy explicitly uses "Marginal / inconclusive" language and the peeking-risk note is always visible on Results |
| `localStorage` cleared by browser (private/incognito mode, cache clear) | History is explicitly documented as local-only and non-durable across devices; export-to-CSV provided as a durable alternative |

---

## 14. Optional future roadmap (explicitly out of v1 scope)

- Add a lightweight backend (FastAPI or Node/Express) plus a database (Supabase/Postgres free tier) to make history shared/multi-device instead of per-browser.
- Sequential testing / always-valid inference for teams that must peek at results before reaching the planned sample size.
- Multi-variant (A/B/n) omnibus test (chi-square or ANOVA) with Bonferroni/Holm-corrected pairwise follow-ups, beyond the current two-variant pairwise engine.
- Direct connectors to product analytics exports (GA4 BigQuery export, Amplitude/Mixpanel CSV formats) with pre-built column-mapping presets.

This roadmap is deliberately excluded from the v1 build so the shipped product stays a zero-backend, instantly deployable static app; see the Tech Stack document for exactly how to layer these in without a rewrite.
