# Cloud Computing and the DAMA-DMBOK: A Critical Review of Impacts on Data Management

**Bashaar Dhoot** · M816 Data Management · The Open University · 2026

> *This article reviews two recent peer-reviewed articles — Mudzunga et al. (2025) on Big Data governance in the public sector, and Zeng et al. (2025) on cloud-native provenance tracking for serverless compute — and evaluates their combined contribution to DAMA-DMBOK2 knowledge areas. Policy and practice recommendations with owners, timelines, and KPIs are proposed throughout.*

| Field | Detail |
|---|---|
| **Module** | M816 Data Management |
| **Author** | Bashaar Dhoot |
| **Student ID** | C2578958 |
| **Word Count** | ~1,514 |

**Articles reviewed:**
- Mudzunga, P. P., Adeyelure, T. S. & Kalema, B. M. (2025) — governance and DQ in the South African public sector
- Zeng, Q., Wu, L., Hou, K., Leng, X. & Chen, Y. (2025) — FaaSTracker: cloud-native provenance for serverless compute

---

## Table of Contents

1. [Key Characteristics of Cloud Computing and Relevance to Data Management](#1-key-characteristics-of-cloud-computing)
2. [Article Summaries](#2-article-summaries)
3. [Comparison and Evaluation Against DAMA-DMBOK2 Knowledge Areas](#3-comparison-and-evaluation)
4. [Policy and Practice Changes](#4-policy-and-practice-changes)
5. [Conclusion](#conclusion)
6. [References](#references)

---

## 1. Key Characteristics of Cloud Computing

Cloud computing reshapes data production, governance, and assurance across DAMA-DMBOK2 in five principal ways:

### 1.1 Elasticity and Scale

Automatic expansion and contraction of compute and storage resources means capacity is no longer a fixed planning constraint. For data management, this shifts Architecture and Operations (DMBOK Ch. 4/6) responsibilities toward dynamic capacity governance, cost attribution, and understanding how scaling events affect availability and reconciliation windows (DAMA International, 2024).

### 1.2 Ephemeral Compute (Serverless / FaaS)

Short-lived, parallel, stateless function executions introduce **provenance gaps**. In-function logs do not capture cross-layer behaviour — what triggered a function, what it consumed, what downstream effects it produced. Metadata and Provenance (DMBOK Ch. 7/12) controls require host- or provider-level tracing beyond what functions themselves can emit. This gap is directly documented and addressed by Zeng et al. (2025).

### 1.3 Managed and Opaque Services with Multi-Tenancy

Cloud providers control the internals of managed services. Data managers cannot inspect infrastructure-level behaviour directly. Governance (DMBOK Ch. 3), Security/Privacy (DMBOK Ch. 12), and procurement must therefore enforce auditability, key management, and DPIA triggers contractually rather than operationally (Mudzunga et al., 2025).

### 1.4 Heterogeneity and Polyglot Persistence

Object stores, NoSQL databases, relational systems, and event streams coexist in modern cloud architectures. Integration (DMBOK Ch. 8) and Architecture (DMBOK Ch. 4) must govern schema evolution, Change Data Capture (CDC), and consumer contract testing across these varied surfaces.

### 1.5 Real-Time and Event-Driven Paradigms

Streaming and eventual consistency models mean data quality cannot be assessed in a nightly batch window. Data Quality (DMBOK Ch. 13) must move to continuous profiling, drift detection, and near-real-time reconciliation.

### Relevance to CityPark

These characteristics demand traceability in ephemeral pipelines, continuous DQ for streams, and enforceable governance across provider boundaries. Cloud benefits organisations like CityPark only if governance (procurement, DPIA, ownership) and technical artefacts (schema registries, provenance capture, DQ gates) are integrated from the start (Mudzunga et al., 2025; Zeng et al., 2025; DAMA International, 2024).

---

## 2. Article Summaries

### Article 1 — Mudzunga et al. (2025)

**Factors Influencing Big Data Governance in Enhanced Service Delivery in South African Public Sector**

> 📰 *Published in the* **South African Journal of Information Management** — a peer-reviewed journal focused on information management research, with particular relevance to public sector and developing-economy contexts.

Mudzunga et al. examine which factors most influence Big Data governance effectiveness in improving public service delivery within a South African municipality. Using a **pragmatic mixed-methods design**, the study:

- Fielded a structured questionnaire to 143 usable respondents (public sector IT and data staff)
- Achieved high reliability: Cronbach's α ≈ 0.939
- Tested a TOE/DOI-based conceptual model across seven hypotheses spanning technological, organisational, environmental, and individual factors

**Regression results (R² = 0.709):**

| Factor | Significance |
|---|---|
| Technological characteristics | ✅ Significant predictor |
| Environmental pressures (regulation) | ✅ Significant predictor |
| Management support | ✅ Significant predictor |
| **DQ management** (planning, assurance, control) | ✅ **Highest impact practical lever** |

**Conclusion:** Stronger governance artefacts (DQ processes), leadership backing (CDO/management), and procurement/capability measures are required to translate Big Data investments into citizen-centred outcomes.

**Limitation:** Municipal scope limits direct transferability; emphasis is on organisational levers over specific cloud-native technical patterns.

---

### Article 2 — Zeng et al. (2025)

**FaaSTracker: Efficient Cross-Layer Provenance Tracking of Serverless Applications With Multi-Source Correlation**

> 📰 *Published in* **IEEE Transactions on Information Forensics and Security** — a leading peer-reviewed journal in information security, forensics, and provenance systems.

Zeng et al. address a specific and well-defined gap: **provenance is broken in serverless/FaaS environments**. Short-lived functions and multi-layer architectures impede accurate behaviour tracing. The authors identify three requirements for a solution:

1. Cross-layer tracing (across function, container, orchestration, and network layers)
2. Non-intrusive capture (no function modifications; no cold-start or latency penalties)
3. Multi-source correlation (linking TCP, container, orchestration, and file events into a coherent graph)

**FaaSTracker's approach:**
- eBPF-based agents placed on worker nodes — no function changes required
- Central correlation server producing function-centred provenance graphs
- Implemented and evaluated on OpenFaaS

**Quantitative results vs. ALASTOR/CLARION baselines:**

| Metric | FaaSTracker Improvement |
|---|---|
| CPU overhead reduction | ≈ 54.0% |
| Memory overhead reduction | ≈ 48.9% |
| Cold start latency reduction | ≈ 21.7% |
| Response latency reduction | ≈ 11.9% |
| Provenance graph completeness | Higher than baselines |

**Limitation:** Relies on host/kernel privileges (eBPF). On managed FaaS or secure containers where kernel hooks are restricted, provider-exposed tracing APIs must substitute.

---

## 3. Comparison and Evaluation Against DAMA-DMBOK2 Knowledge Areas

Mudzunga et al. provide **empirical governance priorities at the organisational level**; Zeng et al. provide a **concrete technical pattern** addressing a clear cloud operational gap. Together, they indicate where DAMA-DMBOK2 knowledge areas need practical updates.

---

### 3.1 Data Governance (DMBOK Ch. 3)

**Mudzunga** shows management support and regulatory pressure materially affect governance outcomes — procurement and accountability are explicit, quantified levers (R² = 0.709). **Zeng** provides the technical evidence trail that governance needs for audits and DPIAs: provenance graphs that reconstruct what happened, when, and at what layer.

> **Evaluation:** Mudzunga explains the *why* and *what to prioritise* (quantified survey evidence); Zeng offers a tested *how* (implemented prototype, measured overheads). Neither provides standard procurement wording or evidence templates — organisations must translate the technical artefacts into contract clauses covering audit rights, provenance export, and DPIA triggers.

---

### 3.2 Data Quality (DMBOK Ch. 13)

Mudzunga identifies DQ management — planning, assurance, and control — as the **highest-impact practical intervention** in its dataset. Cloud characteristics (velocity, streaming, eventual consistency) complicate enforcement: DQ must be continuous and automated, not periodic and manual. Zeng does not directly address DQ, but provenance strengthens root-cause analysis for DQ incidents in ephemeral pipelines.

> **Evaluation:** Mudzunga's empirical weight justifies prioritising continuous DQ controls. Zeng contributes enabling traceability for investigation. Neither article evaluates streaming DQ techniques (profiling, drift detection, windowed aggregates) — a practical gap that DMBOK practice must fill.

---

### 3.3 Metadata and Provenance (DMBOK Ch. 7/12)

Zeng's contribution is **strongest here**. Non-intrusive, cross-layer capture and multi-source correlation yield usable provenance graphs for serverless environments — precisely the environment where traditional logging fails.

> **Evaluation:** High practical value with quantified benefits (≈54% CPU, ≈49% memory reductions; improved completeness). The portability constraint is real: eBPF/host privileges may not be available on managed FaaS. Where they are not, provider-exposed tracing APIs must be specified in procurement and ingested into the central metadata catalogue. DMBOK guidance should be extended with cloud-native provenance patterns and mandatory provenance metadata schemas.

---

### 3.4 Data Architecture, Operations, and Integration (DMBOK Ch. 4/6/8)

Mudzunga shows technological characteristics are strong predictors of governance effectiveness, implying architecture choices (hybrid, multi-cloud) affect governance outcomes. Zeng's host-agent + correlation-server architecture offers an operational pattern for architecture governance: where provider control limits host hooks, specify alternatives in architectural standards.

> **Gap:** Neither article addresses schema evolution, consumer contract testing, or CDC for evented systems — areas DMBOK practice must address via schema registries and forward/backward compatibility rules.

---

### 3.5 Security, Privacy, and Legal (DMBOK Ch. 12)

Both articles converge here. Mudzunga stresses regulatory drivers and DPIA requirements; Zeng demonstrates provenance as a practical security control — enabling intrusion detection, forensic reconstruction, and audit evidence.

> **Evaluation:** Strong complementary case for embedding provenance and traceability requirements in DPIAs, SLAs, and procurement addenda.

---

### Comparative Summary

| Dimension | Mudzunga et al. (2025) | Zeng et al. (2025) |
|---|---|---|
| **Evidence type** | Quantitative survey (R²=0.709, α≈0.939) | Implemented prototype + comparative experiments |
| **Scope** | Organisational governance — public sector | Technical — serverless provenance |
| **DMBOK strength** | Ch. 3 (Governance), Ch. 13 (DQ) | Ch. 7/12 (Metadata/Provenance) |
| **Primary gap** | Context-specific; limited technical detail | OpenFaaS only; requires host privileges |
| **Relationship** | Defines *what* to mandate | Provides *how* to implement one critical control |

---

## 4. Policy and Practice Changes

### Recommendation 1 — Mandate Provenance Capture for Serverless

**Owner:** Integration Lead / Platform Owner  
**Timeline:** Pilot 6–8 weeks  
**Policy:** Require non-intrusive provenance capture (agent or provider trace) for all serverless pipelines in staging and production (Zeng et al., 2025; DAMA International, 2024, Ch. 7/12).

**Actions:**
- Pilot a FaaSTracker-style eBPF agent where platform privileges exist
- Where host hooks are unavailable, require provider trace APIs and ingest into the central metadata catalogue
- Define mandatory provenance fields: `provenance_id`, `source_system`, `ingest_timestamp`, `pipeline_run_id`, `transformation_id`

**KPIs:**
- Provenance completeness ≥ 95% for promoted pipeline runs
- Provenance graphs available for ≥ 95% of incidents within 24 hours

---

### Recommendation 2 — Elevate Data Quality as an Organisational Priority

**Owner:** Data Quality Lead (reporting to CDO/senior sponsor)  
**Timeline:** 4–8 weeks  
**Policy:** Establish a DQ plan and automated DQ gates in CI/CD for both batch and streaming pipelines (Mudzunga et al., 2025; DAMA International, 2024, Ch. 13).

**KPIs:**
- Schema pass rate ≥ 99%
- Reconciliation success ≥ 99.9% for key aggregates
- Mean time to remediate critical DQ failures < 24 hours

---

### Recommendation 3 — Procurement and DPIA Templates

**Owner:** Programme Sponsor / Legal  
**Timeline:** 8–12 weeks  
**Policy:** Require all cloud supplier SLAs to include audit rights, data portability, provenance export obligations, and DPIA triggers for staging extracts (Mudzunga et al., 2025; DAMA International, 2024, Ch. 3/12).

**Actions:**
- Embed sample contract language, acceptance criteria (provenance coverage KPI), and deletion manifests in standard SLA templates
- Route all new cloud contracts through legal review against this template

**KPI:** 100% of new cloud contracts include required data governance addenda

---

### Recommendation 4 — Metadata and Evidence Pack

**Owner:** Data Steward / Metadata Manager  
**Timeline:** 6–12 weeks  
**Policy:** Define mandatory provenance metadata fields and register them in the catalogue (DAMA International, 2024, Ch. 7).

**KPI:** Provenance metadata present for ≥ 95% of records in staging and production

---

### Recommendation 5 — Schema Evolution and Contract Testing

**Owner:** Integration Architect / Platform Team  
**Timeline:** 6–10 weeks  
**Policy:** Adopt a schema registry with compatibility rules and enforce producer–consumer contract tests on all evented and streaming interfaces (DAMA International, 2024, Ch. 8/4).

**KPIs:**
- Breaking change incidents = 0 in production
- Compatibility checks automated for ≥ 95% of builds
- Consumer contract test coverage ≥ 90%

---

### Implementation Sequence (CityPark Pilot)

```
Week 1–2:  Define canonical schemas/CDEs
Week 2–4:  Stand up schema registry; stage pseudonymised extracts to hybrid cloud
Week 4–6:  Instrument provenance (eBPF agent or provider traces)
Week 6–8:  Add CI/CD DQ gates; compile evidence packs (RoPA, DPIA, deletion manifest)
Week 8–10: Train stewards and engineers; refine thresholds and procurement wording
Week 10+:  Scale with governance sign-off; extend CDC coverage
```

### Key Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Managed FaaS restricts eBPF hooks | Use provider trace APIs; correlate centrally |
| Provenance overhead on high-throughput pipelines | Monitor overhead; roll out incrementally with load testing |
| Re-identification risk in high-resolution data | Run DPIAs; enforce pseudonymisation and minimisation; include deletion manifests |
| Cloud vendor lock-in | Require portability/export clauses and open schemas in procurement |
| Low adoption / cultural inertia | Support with training, runbooks, and automated checks that make compliance the path of least resistance |

---

## Conclusion

Cloud computing's defining characteristics — ephemeral compute, managed services, polyglot persistence, and real-time paradigms — create governance gaps that neither traditional DMBOK practice nor research alone fully closes. Mudzunga et al. provide empirical evidence that DQ management and governance structures are the highest-impact organisational levers. Zeng et al. provide a concrete, tested technical pattern for the most acute cloud-native gap: provenance in serverless environments.

Combining governance mandates with cloud-native artefacts — provenance capture, schema registries, and automated DQ gates — is essential for auditable, compliant cloud adoption. Neither the organisational nor the technical dimension alone is sufficient.

---

## References

DAMA International (2024) *DAMA-DMBOK: Data Management Body of Knowledge*. 2nd edn., revised. Basking Ridge, NJ: Technics Publications.

European Parliament and Council (2016) 'Regulation (EU) 2016/679 — General Data Protection Regulation', *Official Journal of the European Union*, L119, pp. 1–88. Available at: http://data.europa.eu/eli/reg/2016/679/oj (Accessed: 17 November 2025).

Information Commissioner's Office (2016) *Data Protection Impact Assessments (DPIAs)*. Available at: https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/accountability-and-governance/guide-to-accountability-and-governance/data-protection-impact-assessments/ (Accessed: 17 November 2025).

Mudzunga, P. P., Adeyelure, T. S. & Kalema, B. M. (2025) 'Factors influencing Big Data governance in enhanced service delivery in South African public sector', *South African Journal of Information Management*, 27(1), pp. 1–7. doi:10.4102/sajim.v27i1.1931.

Wang, J., Kou, L., Kwan, M.-P., Shakespeare, R. M., Lee, K. and Park, Y. M. (2021) 'An Integrated Individual Environmental Exposure Assessment System for Real Time Mobile Sensing in Environmental Health Studies', *Sensors*, 21(12), p.4039. doi:10.3390/s21124039.

World Wide Web Consortium (2013) *PROV-DM: The PROV Data Model*. W3C Recommendation. Available at: https://www.w3.org/TR/prov-dm/ (Accessed: 17 November 2025).

Zeng, Q., Wu, L., Hou, K., Leng, X. & Chen, Y. (2025) 'FaaSTracker: Efficient Cross-Layer Provenance Tracking of Serverless Applications With Multi-Source Correlation', *IEEE Transactions on Information Forensics and Security*, 20, pp. 12552–12565. doi:10.1109/TIFS.2025.3634978.

---

*© 2026 Bashaar Dhoot. Written as part of M816 Data Management, The Open University.*
