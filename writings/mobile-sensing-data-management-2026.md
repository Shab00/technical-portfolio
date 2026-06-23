# Mobile Computing and Data Management: A Critical Review

**Bashaar Dhoot** · M816 Data Management · The Open University · 2026

> *This article reviews Wang et al. (2021) — an empirical study of a composite mobile sensing system for individual environmental exposure assessment — and evaluates its contribution against four DAMA-DMBOK2 knowledge areas. It then proposes concrete policy and practice changes for organisations considering operational mobile sensing deployments.*

| Field | Detail |
|---|---|
| **Module** | M816 Data Management |
| **Author** | Bashaar Dhoot |
| **Student ID** | C2578958 |
| **Word Count** | ~996 |

---

## Table of Contents

1. [Key Characteristics of Mobile Computing and Relevance to Data Management](#1-key-characteristics-of-mobile-computing)
2. [Article Summary — Wang et al. (2021)](#2-article-summary)
3. [Evaluation Against DAMA-DMBOK2 Knowledge Areas](#3-evaluation-against-dama-dmbok2-knowledge-areas)
4. [Policy and Practice Implications](#4-policy-and-practice-implications)
5. [Conclusion](#conclusion)
6. [References](#references)

---

## 1. Key Characteristics of Mobile Computing

Mobile field computing is defined by a cluster of characteristics that are largely absent from fixed infrastructure deployments:

| Characteristic | Data Management Implication |
|---|---|
| **Device and user mobility** | Rich spatio-temporal provenance required — precise timestamps, location accuracy, calibration histories |
| **Constrained resources** (battery, local storage) | Trade-offs between sampling frequency and battery lifetime; local buffering versus timely synchronisation |
| **Intermittent and variable connectivity** | Bursty data streams when devices resynchronise; synchronisation windows must be explicitly managed |
| **Heterogeneous hardware** | Sensor placement and fidelity vary; duty cycles and charging regimes affect data completeness |
| **High-resolution location signals** | Privacy exposure — contextual and location data can reveal sensitive personal information |

These characteristics propagate directly into core data management responsibilities:

- **Data quality** is vulnerable to sampling gaps, sensor drift, and urban canyon GPS error
- **Metadata management** must record device model, sampling rate, location accuracy, and calibration version
- **Data integration** must reconcile heterogeneous objective (sensor) and subjective (survey) streams into time-aligned records
- **Data security and privacy** must address consent, pseudonymisation, short retention, and secure transfer

Wang et al. (2021) provide an empirical lens for assessing how these pressures play out in practice (DAMA International, 2024).

---

## 2. Article Summary

**Wang, J., Kou, L., Kwan, M.-P., Shakespeare, R. M., Lee, K. and Park, Y. M. (2021)**
*An Integrated Individual Environmental Exposure Assessment System for Real Time Mobile Sensing in Environmental Health Studies*
**Sensors, 21(12), p.4039. doi:10.3390/s21124039**

> 📰 *Published in* **Sensors** (MDPI) — a peer-reviewed open-access journal covering sensor technologies and their applications across scientific domains.

Wang et al. present an **Individual Environmental Exposure Assessment System** combining:

- Portable pollutant and noise sensors
- Wearable GPS trackers
- Ecological Momentary Assessment (EMA) questionnaires
- Activity diaries
- Contextual GIS data

```
Participant carries device bag
        │
        ├── Portable sensors (pollutants, noise)
        ├── GPS wearable tracker
        └── EMA questionnaire prompts
                │
                ▼
        Seven-day data collection
                │
                ▼
        Person-level exposure metrics
        (e.g., 24-hour sound exposure)
```

### Study Design

Two pilots were run:

| Site | Participants | Valid GPS Cases | Duration per participant |
|---|---|---|---|
| Chicago, USA | 45 recruited | 34 valid GPS cases | 7 days |
| Beijing, China | ~120 participants | — | 7 days |

Sensors ran for approximately 48 hours per charge and required recharging throughout the study period.

### Key Findings

Portable sensor measures were **consistently higher and less biased** than static residence-based estimates (paired tests p < 0.01). The composite approach demonstrated:

- Detection of temporal exposure spikes invisible to static methods
- Finer micro-environment discrimination
- Reduced static-estimate bias

### Acknowledged Limitations

- Modest sample sizes
- Calibration shortcomings at one site
- Device placement and battery management issues
- Ethical constraints prevented sharing high-resolution georeferenced data

---

## 3. Evaluation Against DAMA-DMBOK2 Knowledge Areas

### 3.1 Data Integration and Interoperability (DMBOK Ch. 8)

**Strength:** Wang et al. demonstrate the value of fusing heterogeneous streams — sensor readings, self-reports, and contextual GIS data — and show how time-alignment reveals exposure dynamics that static methods cannot detect. The composite approach is a working proof-of-concept for multi-source integration in field environments.

**Weakness:** The paper offers few reusable engineering artefacts. No data formats, APIs, sample schemas, or ETL patterns are published. The integration methodology is described at a conceptual level sufficient for academic reproducibility but not for operational adoption.

**Practice gap:** Implementers need:
- Explicit ETL patterns for fusing sensor and survey streams
- Versioned mapping specifications (field-by-field)
- Provenance aligned with recognised standards such as W3C PROV (World Wide Web Consortium, 2013)
- Sample schemas with time-alignment logic documented

---

### 3.2 Data Quality (DMBOK Ch. 13)

**Strength:** The empirical comparison convincingly demonstrates reduced bias and richer temporal detail from portable sensing versus static residence estimates. The statistical validation (paired tests, p < 0.01) provides a credible quality argument for the mobile approach.

**Weakness:** Operational failure modes are noted but not translated into remediation workflows. Battery outages, calibration drift, and placement variation are acknowledged; their impact on specific quality dimensions (completeness, accuracy, timeliness) is not quantified or addressed procedurally.

**Practice gap:** Operational deployments need:
- Automated quality pipelines with per-record quality flags
- Calibration logs attached to each record
- Documented imputation or flagging rules for gaps
- Numeric acceptance metrics (e.g., completeness ≥ 95% per device per day)

---

### 3.3 Metadata Management (DMBOK Ch. 12)

**Strength:** The composite design makes provenance essential and the paper identifies the necessary metadata items: device identifier, sampling rate, calibration version, and location accuracy. This is a useful baseline for metadata schema design.

**Weakness:** No formal metadata specification or controlled vocabularies are provided. There is no central catalogue design, no schema definition for provenance records, and no validation approach.

**Practice gap:** Data stewards need:
- A per-record metadata schema (e.g., `provenance_id: UUID`; `gps_accuracy_m ≤ 20`; `calibration_version`; `device_model`)
- Controlled vocabularies for sensor type, placement category, and data source
- A central catalogue to support validation and cross-study interpretation

---

### 3.4 Data Security and Privacy (DMBOK Ch. 7)

**Strength:** The study appropriately prioritises ethics — IRB approval was obtained and high-resolution georeferenced data was not published. This demonstrates awareness of the privacy risks of high-resolution location and contextual signals.

**Weakness:** The paper omits concrete governance artefacts entirely. There is no documented pseudonymisation pipeline, no consent-attached dataset structure, no retention schedule, and no secure transfer protocol described.

**Practice gap:** Under current regulatory frameworks, operational deployments must add:
- A Record of Processing Activities (RoPA) — GDPR Article 30 (European Parliament and Council, 2016)
- A Data Protection Impact Assessment (DPIA) where high-resolution location or health proxies are used — GDPR Article 35
- Documented pseudonymisation and consent-binding pipelines
- Retention schedules with deletion evidence

The ethical constraint that prevented data sharing in the study is itself evidence that these controls are non-trivial and must be planned, not retrofitted (Information Commissioner's Office, 2016).

---

## 4. Policy and Practice Implications

Wang et al. provide empirical grounds for composite mobile sensing where granular exposure or event detection matters. Translating these findings into operational practice requires a staged programme across five workstreams:

---

### Workstream 1 — Metadata and Provenance Schema

**Owner:** Data Steward  
**Timeline:** 2–4 weeks  
**Actions:**
- Mandate per-record metadata at ingest: `provenance_id` (UUID), pseudonymised device ID, device model, sampling rate, battery status at capture, timestamp, `gps_accuracy_m`, `calibration_version`
- Publish schemas in a central catalogue
- Validate at ingest; reject or flag records failing schema

**KPI:** Schema validation pass rate ≥ 99%

---

### Workstream 2 — Device Lifecycle and Quality Pipelines

**Owner:** Device/IT Lead  
**Timeline:** Pilot 1–3 months  
**Actions:**
- Treat sensors as managed assets: procure, stage, calibrate, provide placement guidance
- Implement automated profiling to detect sampling gaps, low battery events, and location anomalies
- Attach quality flags per record; raise remediation tickets for systematic failures
- Persist immutable before/after snapshots for audit

**KPI:** Device data completeness ≥ 95% per device per day; calibration events logged and traceable

---

### Workstream 3 — Privacy Engineering and Governance

**Owner:** Privacy Lead  
**Timeline:** Immediate — before any live deployment  
**Actions:**
- Bind consent metadata to records at collection
- Apply sticky pseudonymisation for all test and staging exports
- Enforce encrypted transfers and short retention for staging files
- Produce a documented RoPA (GDPR Art. 30) and DPIA (GDPR Art. 35) for any deployment processing high-resolution geolocation or health proxies

> ⚠️ GDPR Article 35 triggers where processing is *"likely to result in a high risk to the rights and freedoms of natural persons"* — high-resolution location tracking combined with health-adjacent data meets this threshold (European Parliament and Council, 2016).

---

### Workstream 4 — Pilots and Acceptance Criteria

**Owner:** Programme Lead  
**Timeline:** Iterative  
**Actions:**
- Run small pilots with predefined acceptance thresholds before any scale deployment
- Require two successful dress rehearsals meeting acceptance criteria before scaling

**KPIs:**
- Schema pass rate ≥ 99%
- Data completeness ≥ 95% per device per day
- Reconciliation match ≥ 99.9% for key aggregates

---

### Workstream 5 — Ongoing Governance KPIs

**Owner:** Quality Lead  
**Timeline:** Ongoing  
**Metrics to track:**
- Daily data completeness percentage per device
- Percentage of records passing automated quality checks
- Calibration events logged per device per deployment
- Reconciliation match for key exposure aggregates
- DPIA and RoPA review cycle (at least annually)

---

## Conclusion

Wang et al. (2021) demonstrate convincingly that composite mobile sensing reduces bias and reveals temporal exposure dynamics that static methods cannot detect. The empirical case for the approach is well-made. The gap is operational: no metadata schemas, no quality engineering patterns, no privacy artefacts, and no reusable integration specifications are provided.

To move from research prototype to reliable operational use, data management practice must supply what the article leaves out: metadata schemas, automated quality pipelines, privacy artefacts, and governance controls. Without these, mobile sensing deployments are difficult to audit, difficult to reproduce, and difficult to defend under GDPR.

---

## References

DAMA International (2024) *DAMA-DMBOK: Data Management Body of Knowledge*. 2nd edn., revised. Basking Ridge, NJ: Technics Publications.

European Parliament and Council (2016) 'Regulation (EU) 2016/679 — General Data Protection Regulation', *Official Journal of the European Union*, L119, pp. 1–88. Available at: http://data.europa.eu/eli/reg/2016/679/oj (Accessed: 17 November 2025).

Information Commissioner's Office (2016) *Data Protection Impact Assessments (DPIAs)*. Available at: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-impact-assessments/ (Accessed: 17 November 2025).

Wang, J., Kou, L., Kwan, M.-P., Shakespeare, R. M., Lee, K. and Park, Y. M. (2021) 'An Integrated Individual Environmental Exposure Assessment System for Real Time Mobile Sensing in Environmental Health Studies', *Sensors*, 21(12), p.4039. doi:10.3390/s21124039.

World Wide Web Consortium (2013) *PROV-DM: The PROV Data Model*. W3C Recommendation. Available at: https://www.w3.org/TR/prov-dm/ (Accessed: 17 November 2025).

---

*© 2026 Bashaar Dhoot. Written as part of M816 Data Management, The Open University.*
