# M&A Entity Governance Console Visual Redesign Previews

This directory records presentation-only visual modernization previews for the Harbor M&A Entity Governance Console (`src/onboarding/web/index.html`, `login.html`, `app.css`, `app.js`).

## Distinction from Historical Acceptance Evidence

- **Immutable historical records:** All prior acceptance runs under `docs/evidence/pass1/`, `docs/evidence/pass2/`, `docs/evidence/pass3/`, `docs/evidence/pass4/`, `docs/evidence/pass5/`, `docs/evidence/annual/`, `docs/evidence/portable/`, `docs/evidence/multi-company/`, `docs/evidence/hubspot-native/`, and `docs/evidence/lakehouse-native/` (including all 59 historical screenshots and preservation manifests) remain **preserved byte-for-byte**.
- **Presentation previews (this directory):** Captured against a fresh live local PostgreSQL 17.11 and dbt financial publication stack using real Chromium (`1440x1080`, `390x900`, `320x900`), comparing the published `origin/main` dark interface (`before-*.png`) directly against the redesigned M&A Entity Governance Console (`after-*.png`).

## Captured Views

- `before-login-1440.png` vs `after-login-1440.png`: Local operator authentication surface and PostgreSQL governance boundaries.
- `before-portfolio-1440.png` vs `after-portfolio-1440.png`: Portfolio overview with top publication/period/company ribbon, hairline metric bar, admission readiness ledger, open variances, and reporting perimeter summary.
- `before-finance-1440.png` vs `after-finance-1440.png`: Financial reconciliation with tabular numeric alignment, highlighted ERP posting differences, intercompany evidence, and payment allocations.
- `after-history-1440.png` and `after-company-1440.png`: Reporting version history / restatement bridge and operating-company detail view.
- `after-mobile-portfolio-390.png` and `after-mobile-portfolio-320.png`: Zero-overflow narrow-viewport layouts.

Exact SHA-256 bindings for baseline web files, redesigned web files, and all preview captures are recorded in [provenance.json](provenance.json).
