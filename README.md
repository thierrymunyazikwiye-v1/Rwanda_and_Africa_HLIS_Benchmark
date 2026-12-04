# GUIPDH — Global Universities Insight & Performance Data Hub (Rwanda & Africa HLIS)

**Live Dashboard:** [https://thierrymunyazikwiye-v1.github.io/Rwanda_and_Africa_HLIS_Benchmark/](https://thierrymunyazikwiye-v1.github.io/Rwanda_and_Africa_HLIS_Benchmark/)

## Overview
**GUIPDH (Global Universities Insight & Performance Data Hub)** is an interactive higher education benchmarking prototype designed to monitor, compare, and analyze institutional performance across **Rwanda** and **Pan-African** Higher Learning Institutions (HLIs).

The platform structures institutional indicators across a **Four-Tier Analytical Framework**:
1. **Tier 1 — Deep Descriptive:** Comparative institutional baselines, PhD faculty ratios, bibliometric output per faculty, 6-month graduate employability, and normalized composite scores.
2. **Tier 2 — Diagnostic Drivers:** Root-cause variance analysis examining structural drivers such as doctoral faculty density, teaching loads, and industry co-supervision.
3. **Tier 3 — Predictive Trajectory:** Multi-year projection scenarios (2027–2030) modeling doctoral completion velocity and R&D investment impacts.
4. **Tier 4 — Prescriptive Actions:** Prioritized policy interventions and resource allocation strategies ranked by expected institutional impact.

---

## Data & Methodology Disclaimer
> **Sample Baseline Notice:** The institutional records pre-loaded in this public web prototype represent **illustrative baseline figures** curated for structural demonstration and analytical modeling. They do not constitute official audited statutory returns. Live institutional deployments are designed to connect to verified institutional data pipelines under strict role-based access control and data sovereignty policies.

### Composite Score Formula (Prototype Weighting)
$$\text{Composite HLIS Score} = (0.35 \times \text{PhD Faculty \%}) + (0.35 \times \min(\text{Pubs/Faculty} \times 25, 100)) + (0.30 \times \text{Employability \%})$$

---

## Key Features
- **Regional & Academic Cycle Filtering:** Filter benchmarks across *All Regions*, *Rwanda National HLIs*, *East African Community (EAC)*, and *Pan-African Peers* across academic cycles.
- **Interactive 4-Tier Analytical Switcher:** Seamlessly toggle between Descriptive, Diagnostic, Predictive, and Prescriptive views.
- **Searchable Benchmark Registry:** Search and inspect institutional indicators and verification statuses.
- **Institutional Data Submission Portal:** Prototype intake form that computes normalized composite scores and appends provisional records (`Pending Audit`) to the session registry.
- **One-Click CSV Export:** Download filtered benchmark datasets directly for offline statistical analysis.

---

## Author & Attribution
- **Author:** Thierry Munyazikwiye  
- **Repository:** [thierrymunyazikwiye-v1/Rwanda_and_Africa_HLIS_Benchmark](https://github.com/thierrymunyazikwiye-v1/Rwanda_and_Africa_HLIS_Benchmark)

If you reference or adapt this analytical framework or interface, please cite:
> Munyazikwiye, T. (2026). *GUIPDH: Global Universities Insight & Performance Data Hub — Rwanda & Africa HLIS Benchmark*. GitHub Repository: `https://github.com/thierrymunyazikwiye-v1/Rwanda_and_Africa_HLIS_Benchmark`

---

## License
This project is licensed under the **MIT License** — see the [LICENSE](./LICENSE) file for details.
