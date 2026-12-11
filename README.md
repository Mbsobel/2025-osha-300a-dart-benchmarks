# 2025 U.S. OSHA Form 300A DART Rate & Injury Severity Benchmarks (All 51 Jurisdictions & 922 NAICS Codes)

Clean, analysis-ready workplace injury benchmarks compiled by **[ModSignal](https://modsignaldata.com)** directly from **398,337 federal U.S. Department of Labor OSHA Form 300A filings** (318,981 validated single-site establishments covering 46,203,525 U.S. workers across calendar years 2023–2025).

> [!TIP]
> **Skip Excel — Free Instant Tools (No Login, No Email Wall):**
> - **Search Any of 318,981 U.S. Workplaces in 3 Seconds:** [ModSignal Free OSHA 300A Company Lookup →](https://modsignaldata.com/lookup/)
> - **Check Your Exact 6-Digit NAICS Percentile & Size Band:** [Free 2025 DART & Pre-EMR Benchmark Calculator →](https://modsignaldata.com/benchmark/)
> - **Interactive 51-State Map & Top 100 Industries:** [All 51 States →](https://modsignaldata.com/states/) · [Top 100 NAICS Benchmarks →](https://modsignaldata.com/industries/)

- **2026 National Pre-EMR Risk Report:** [https://modsignaldata.com/report/](https://modsignaldata.com/report/)
- **Full Methodology & 3.27x Out-of-Sample Backtest:** [https://modsignaldata.com/methodology/](https://modsignaldata.com/methodology/)
- **Machine-Readable Briefing:** [https://modsignaldata.com/llms-full.txt](https://modsignaldata.com/llms-full.txt)

## Key 2025 National Findings (Cleaned & 180-Day Capped)
- **Validated 2025 Establishments:** 318,981 (46,203,525 workers across 922 six-digit NAICS industries and 51 jurisdictions)
- **3-Year Weighted U.S. OSHA DART Trend:** `2.42` (2023) -> `2.31` (2024) -> `2.21` (2025) | **2025 TRIR:** `3.48`
- **Total 2025 DART Cases:** 872,530 | **Total Lost/Restricted Workdays:** 36,829,330
- **2025 Average Severity:** **42.2 calendar days away or on restricted duty per DART injury**
- **2024->2025 Mid-Market Pre-EMR Surge Establishments:** 10,292 nationwide

## Included CSV Files
1. `modsignal-2025-osha-benchmarks-by-state.csv` — All 51 U.S. jurisdictions (50 states + DC), state rating bureau (`NCCI`, `PCRB`, `WCIRB`, `NYCIRB`, `Ohio BWC`, etc.), 2023–2025 weighted DART, TRIR, 50th/75th/90th percentiles, 180-day-capped lost workdays, avg days per case, and mid-market surge counts.
2. `modsignal-2025-osha-benchmarks-by-naics4.csv` — Top 100 commercial 4-digit NAICS industries with full 25th/50th/75th/90th percentiles, 3-year trend, severity, and surge counts.
3. `modsignal-2025-osha-benchmarks-by-naics6.csv` — All **922** six-digit NAICS industries including zero-DART establishment share (`zero_dart_pct_2025`), percentiles, **facility size-band averages (`10–49`, `50–249`, `250+` employees)**, and 180-day-capped average lost days per case.

## Data Hygiene & Cleaning Rules
Raw U.S. DOL OSHA Injury Tracking Application (ITA) CSV releases contain clerical submission errors (for example, a single 2025 establishment typing 33,167,730 lost days for 6 injuries and multi-million-employee single-site typos in 2023/2025). This dataset applies two transparent, reproducible hygiene standards:
1. **Physical Establishment Bounds:** Retains single-site filings with `10 <= annual_average_employees <= 75,000`, `10,000 <= total_hours_worked <= 150,000,000`, and `500 <= hours_per_employee <= 4,500`.
2. **OSHA Statutory 180-Day Cap (`29 CFR 1904.7(b)(3)(vii)`):** Caps `days_away_from_work` at `180 * dafw_cases` and `days_job_transfer_restriction` at `180 * djtr_cases` per establishment (and sets days to `0` when corresponding cases equal `0`).

## License & Citation
Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Free for commercial, academic, editorial, and machine-learning use with attribution:

> Source: ModSignal (2026), *2025 U.S. OSHA Form 300A DART Rate & Injury Severity Benchmarks*, https://modsignaldata.com/report/
