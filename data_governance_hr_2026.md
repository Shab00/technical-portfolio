# Operationalising Data Governance for Sensitive HR Data

> Integrating Provenance, Data Quality Drift Detection, and Compliance Controls

---

## Table of Contents

1. [Topic Description and Relevance](#1-topic-description-and-relevance)
2. [Article Summaries](#2-article-summaries)
   - [Article 1 — Zeng et al. (2025): FaaSTracker](#article-1--zeng-et-al-2025)
   - [Article 2 — Zichichi et al. (2022): Multi-DLT GDPR Architecture](#article-2--zichichi-et-al-2022)
   - [Article 3 — Kurian and Allali (2024): KL Divergence Drift Detection](#article-3--kurian-and-allali-2024)
3. [Comparison, Contrastive Analysis and Evaluation](#3-comparison-contrastive-analysis-and-evaluation)
   - [3.1 Data Governance](#31-data-governance-dama-dmbok2-ch-3)
   - [3.2 Data Quality Management](#32-data-quality-management-dama-dmbok2-ch-13)
   - [3.3 Data Security and Privacy](#33-data-security-and-privacy-dama-dmbok2-ch-7)
   - [3.4 Metadata and Data Lineage Management](#34-metadata-and-data-lineage-management-dama-dmbok2-ch-12)
4. [Discussion: Policy and Practice Implications](#4-discussion-policy-and-practice-implications)
5. [Conclusion](#5-conclusion)
6. [References](#references)

---

## 1. Topic Description and Relevance

Achieving robust, auditable data governance is anchored in **DAMA-DMBOK2**, which defines data governance as:

> *"the exercise of authority and control (planning, implementation, monitoring, and enforcement) over the management of data assets"*
> — DAMA International (2024, Ch. 3, §1, p. 69)

The recent proliferation of digital HR and absence data, accelerated by AI and distributed architectures, directly tests these principles and exposes risks where technical adoption outpaces policy. Organisations must not only comply with the **General Data Protection Regulation (GDPR)** (European Parliament and Council, 2016; DAMA International, 2024, Ch. 7, §2.1.2, pp. 236–237), but must operationalise data management fundamentals:

- Tracing data flows (Ch. 12, §4.1, pp. 417–419)
- Monitoring data quality (Ch. 13, §1.2, pp. 427–428)
- Enforcing access, authentication, audit, and authorisation controls (Ch. 7, §1.3.6, pp. 217–218; §2.3.5, pp. 241–245)

DAMA's insistence that governance must be **"embedded"** rather than *"an add-on process"* (Ch. 3, §1.2, pp. 73–74) implies that siloed technical implementations risk systemic failures in audit, compliance, and data integrity (Ch. 13, §1.3.4, pp. 434–436; §2.7.2, pp. 446–447).

### Ethical Dimension

Beyond legal compliance, HR data governance carries significant ethical weight. Employees have a legitimate expectation that absence and performance records are handled with discretion and traceable accountability. Automated monitoring of workforce data can affect individual rights, trust, and employment relationships (DAMA International, 2024, Ch. 2, §1, p. 23; Ch. 7, §1, p. 209). Governance that fails to embed ethical consideration is incomplete regardless of technical sophistication.

### The CityPark Context

This review draws on experience with **CityPark**, a leisure and facilities management organisation whose HR data migration from `oldBooking` to `newBooking` provides a concrete case in which these DAMA principles were tested.

The migration pipeline illustrates where DAMA-prescribed lineage capture, quality checkpoints, and access audit controls must be applied at each transition stage — demonstrating that governance cannot be retrofitted after migration (DAMA International, 2024, Ch. 12, §4.1, pp. 417–419; Ch. 3, §1.2, p. 74).

```
oldBooking ──[lineage capture]──► ETL Pipeline ──[quality checkpoint]──► newBooking
                │                                        │                     │
           Provenance                              Drift Detection        Access Audit
           (Zeng et al.)                        (Kurian & Allali)      (Zichichi et al.)
```
*Figure 1: CityPark HR data migration pipeline annotated with DAMA governance controls at each stage (DAMA International, 2024, Ch. 3, §2.1, p. 81; Ch. 12, §6, pp. 421–423).*

### Scope of This Review

This review addresses three DAMA pillars:

| Pillar | DAMA Reference | Article(s) |
|---|---|---|
| Technical provenance and lineage for traceability and audit | Ch. 12, §1.3.2, pp. 399–401; §4.1, pp. 417–419 | Zeng et al. (2025) |
| Continuous data quality monitoring and drift detection | Ch. 13, §1.2, p. 428; §2.7.2, pp. 446–447 | Kurian & Allali (2024) |
| Security and compliance controls | Ch. 7, §1, p. 209; §2.1.2, pp. 236–237 | Zichichi et al. (2022) |

---

## 2. Article Summaries

### Article 1 — Zeng et al. (2025)

**FaaSTracker: Efficient Cross-Layer Provenance Tracking of Serverless Applications with Multi-Source Correlation**

> 📰 *Published in* **IEEE Transactions on Information Forensics and Security** — a leading peer-reviewed journal in information security and forensics, representing research at the leading edge of provenance systems.

Zeng et al. (2025) operationalise DAMA's Metadata and Data Lineage Management requirements (DAMA International, 2024, Ch. 12, §1.3.2, pp. 399–401; §4.1, pp. 417–419) by introducing **FaaSTracker**: a non-intrusive, cross-layer provenance system that automates event capture across serverless environments.

**Key findings:**

| Metric | Result |
|---|---|
| CPU overhead reduction vs. comparable systems | 54% |
| Provenance completeness | High across realistic serverless workloads |
| Production viability | Confirmed for cloud- and AI-powered HR platforms |

The article confirms that non-intrusive provenance is feasible at production scale. However, it confines itself to technical design and evaluation — organisational integration, stewardship of provenance data, and policy linkage are left for future work. This is precisely where Zichichi et al.'s governance architecture and Kurian and Allali's drift detection offer complementary capabilities (DAMA International, 2024, Ch. 3, §1.2, p. 74).

---

### Article 2 — Zichichi et al. (2022)

**Data Governance Through a Multi-DLT Architecture in View of the GDPR**

> 📰 *Published in* **Cluster Computing** — an established peer-reviewed journal covering distributed systems, providing a rigorous, architecture-grounded treatment of GDPR compliance through Distributed Ledger Technologies (DLTs).

Zichichi et al. (2022) design a **Personal Information Management System (PIMS)** with DLT-powered authorisation, encrypted user storage, and blockchain-backed auditability — directly addressing DAMA's mandates for accountability, transparency, and role separation (DAMA International, 2024, Ch. 3, §1.3.4–1.3.5, pp. 78–79; Ch. 7, §2.3.5.4, pp. 244–245).

**Strengths:**
- Preventive governance controls embedded in architectural design
- Cryptographically enforced access and authorisation
- Blockchain-backed immutable audit trails

**Identified gaps:**
- Data erasure challenges under GDPR's 'right to be forgotten'
- Role ambiguity in decentralised ecosystems (DAMA International, 2024, Ch. 7, §5.4–5.5, pp. 250–252)
- Reliance on off-chain storage and pruning points to the continuing necessity of hybrid governance for full DAMA maturity

These gaps are directly relevant to the lineage completeness that Zeng et al.'s provenance system is designed to provide.

---

### Article 3 — Kurian and Allali (2024)

**Detecting Drifts in Data Streams Using Kullback-Leibler (KL) Divergence Measure for Data Engineering Applications**

> 📰 *Published in the* **Journal of Data, Information and Management** — a peer-reviewed journal focused on applied data management, offering a practically grounded contribution to real-time data quality monitoring.

Kurian and Allali (2024) apply the **Population Stability Index (PSI)** as the primary operational metric for drift detection across streaming data environments. While the article's title foregrounds Kullback-Leibler (KL) divergence as the theoretical foundation, the applied method centres on PSI — which operationalises KL divergence into an interpretable, threshold-based metric suited to operational data quality monitoring.

```
KL Divergence (theoretical foundation)
        │
        ▼
Population Stability Index / PSI (operational implementation)
        │
        ▼
Threshold-Based Drift Alert ──► Escalation (gap: no automated remediation)
```

This exemplifies DAMA's requirement for auditable, ongoing quality measurement (DAMA International, 2024, Ch. 13, §1.3.4, pp. 434–436; §2.7.2, pp. 446–447). However, the response cycle ends at **detection** rather than automated remediation — a gap that connects naturally to the audit trail capabilities of Zeng et al.'s provenance system, which could supply the root-cause context needed to complete the remediation loop (Ch. 13, §1.2, p. 428).

---

## 3. Comparison, Contrastive Analysis and Evaluation

Each article is evaluated against three criteria derived from DAMA-DMBOK2:

1. **Completeness** of DAMA knowledge area coverage
2. **Scalability** and practical application
3. **Contribution to integrated, policy-driven governance**, rather than isolated technical capability

*(DAMA International, 2024, Ch. 3, §2.17, pp. 93–94; Ch. 12, §6, pp. 421–423)*

---

### 3.1 Data Governance (DAMA-DMBOK2, Ch. 3)

DAMA defines data governance as *"the exercise of authority and control"* requiring enterprise-wide integration of strategic oversight, compliance, and organisational adaptation (DAMA International, 2024, Ch. 3, §1, p. 69).

| Article | Governance Approach | DAMA Alignment |
|---|---|---|
| **Zichichi et al. (2022)** | **Preventive** — controls embedded in architecture, structurally blocking non-compliant actions | Ch. 3, Table 5, p. 80 |
| **Zeng et al. (2025)** | **Detective** — surfaces evidence after events occur | Ch. 3, §2.11, pp. 89–90 |
| **Kurian & Allali (2024)** | **Operational measurement** — ongoing, actionable quality controls | Ch. 3, §1.2, p. 74; Ch. 13, §1.3.4 |

> ⚠️ **Key Finding:** These two approaches — preventive enforcement and detective audit (Ch. 7, §1.3.6.1, p. 217) — are complementary, not substitutes. No single article spans both, and integrated deployment is required for full DAMA maturity.

Kurian and Allali provide ongoing operational measurement supporting DAMA's call for measurable, actionable controls, though ownership remains isolated to technical teams, contrary to DAMA's enterprise-wide stewardship mandate (Ch. 3, §1.3.5, pp. 78–79). None of the three articles fully illustrate DAMA's holistic governance vision — which demands orchestration of controls with strategy, clear roles, and continual improvement (Ch. 3, §2.5, p. 84; §2.17, pp. 93–94).

**Ethical note:** The ethical dimension is acute under GDPR Articles 13–14 (European Parliament and Council, 2016). Employees have a legitimate interest in transparency about how their data is used — a standard none of the articles directly addresses.

```
┌─────────────────────┬──────────────────────┬──────────────────────┐
│   Data Stewardship  │  Quality Assurance   │  Governance Oversight│
│ (Zichichi et al.)   │  (Kurian & Allali)   │  (All three: partial)│
└─────────────────────┴──────────────────────┴──────────────────────┘
         Mapped to DAMA Operating Framework (Ch. 3, Figure 19, p. 85)
```
*Figure 2: Distribution of governance, QA, and stewardship roles in the solution architecture, reflecting DAMA's operating framework and turning abstract structures into actionable HR data governance controls.*

---

### 3.2 Data Quality Management (DAMA-DMBOK2, Ch. 13)

DAMA's Data Quality Management knowledge area requires **continuous improvement, objective measurement, and root-cause analysis** (DAMA International, 2024, Ch. 13, §1.2, pp. 427–428; §1.3.2, pp. 429–432).

| Quality Pillar | Article | Capability | Gap |
|---|---|---|---|
| **Measurement** | Kurian & Allali (2024) | PSI drift alerts, closed-loop metrics | Cycle ends at detection — no remediation |
| **Integrity** | Zichichi et al. (2022) | Immutable logs | No granular quality dimension measurement |
| **Root-cause analysis** | Zeng et al. (2025) | Provenance & lineage tracing | Does not automate remediation |

Each solution strengthens one quality pillar — measurement, integrity, and root-cause respectively — but a truly closed-loop DAMA data quality programme remains incomplete without their integration (Ch. 13, §1.3.4, pp. 434–436).

```
Data Quality Pass Rate (CityPark HR Migration — Illustrative)

Before continuous measurement:
  ████░░░░░░░░  ~40% pass rate

After implementing PSI alerts + lineage tracing:
  ████████████  ~85% pass rate
```
*Figure 3: Data quality pass rate trends before and after implementing continuous measurement and feedback loops during CityPark's HR system migration — demonstrating the practical effect of DAMA's closed-loop quality management (Ch. 13, §1.3.4, pp. 434–436).*

---

### 3.3 Data Security and Privacy (DAMA-DMBOK2, Ch. 7)

DAMA requires security to be **integrated, proactive, and policy-driven** (DAMA International, 2024, Ch. 7, §1, pp. 209–210; §1.2.2, p. 214).

| DAMA's 'Four A's' | Article | Implementation |
|---|---|---|
| **Authentication** | Zichichi et al. | Cryptographic enforcement |
| **Authorisation** | Zichichi et al. | DLT-powered role-based access |
| **Access** | Zichichi et al. | Encrypted user storage |
| **Audit** | Zeng et al. | Forensic provenance trails post-event |
| **Early Warning / Anomaly** | Kurian & Allali | Drift detection as a first-line security signal |

Zichichi et al. most comprehensively enact DAMA's four A's (Ch. 7, §1.3.6.1, p. 217) through cryptographic enforcement, though erasure and legal ambiguity challenges persist (Ch. 7, §5.4–5.5, pp. 250–252).

> 💡 **Notable insight:** A statistically significant shift in HR data distributions — such as a sudden change in sickness absence patterns — may indicate **unauthorised modification**, making drift detection a first-line security signal (Ch. 7, §2.3.5.3.2, pp. 243–244).

Each article addresses one security strand, but the fully integrated system DAMA advocates (Ch. 7, §6, pp. 252–253) is not covered fully by any single article.

---

### 3.4 Metadata and Data Lineage Management (DAMA-DMBOK2, Ch. 12)

Metadata management is DAMA's **foundation of trust and audit** (DAMA International, 2024, Ch. 12, §1.2, p. 398; §4.1, pp. 417–419).

| Article | Strength | Weakness |
|---|---|---|
| **Zeng et al. (2025)** | Technical lineage capture (Ch. 12, §4.1, pp. 417–419; §1.3.2.2, pp. 400–401) | Lacks business glossary and stewardship integration (Ch. 12, §1.3.5.2, pp. 403–404) |
| **Zichichi et al. (2022)** | Centralises access and rights metadata (Ch. 12, §1.3.2.1–1.3.2.2, pp. 400–401) | Falls short on business metadata linkage |
| **Kurian & Allali (2024)** | Continuously updated quality-driven repositories (Ch. 12, §2.3.3, p. 414; §2.4, p. 415) | Presupposes mature metadata infrastructure neither other article provides |

```
Field: employee_id
  ├── Origin: oldBooking.staff_records (2019-03-01)
  ├── Transform: anonymisation_step_v2 (2024-11-15)
  ├── Owner: HR Data Steward <hr-dq@citypark.org>
  └── Current: newBooking.hr_core.staff_id (GDPR-compliant)
```
*Figure 4: Field-level lineage and schema management enabling DAMA-standard audit and compliance artefacts — CityPark `newBooking` platform (DAMA International, 2024, Ch. 12, §4.1, pp. 417–418). Each field-level trace provides a regulator-ready record of data origin, transformation, and ownership.*

> ⚠️ Without cohesive, business-aligned metadata and lineage (Ch. 12, §1, pp. 395–397), there is always risk of audit failure — making metadata the **foundational gap** that integrated deployment must first address.

```
┌──────────────────────────────────────────────────────────────────┐
│              Unified Operational Controls Dashboard               │
├───────────────────┬────────────────────┬─────────────────────────┤
│  Provenance Events│  Compliance Logs   │  Drift Alerts           │
│  (Zeng et al.)    │  (Zichichi et al.) │  (Kurian & Allali)      │
│  Lineage traces   │  DLT audit entries │  PSI threshold breaches │
└───────────────────┴────────────────────┴─────────────────────────┘
                  DAMA-Compliant Governance View
           (Ch. 12, §6, pp. 421–423; Ch. 3, §2.11, pp. 89–90)
```
*Figure 5: Unified operational controls combining metadata, provenance, and security in the CityPark HR scenario — cornerstone of DAMA-compliant, mature data management. Provenance events, compliance logs, and drift alerts converge into a single operational view, directly instantiating DAMA's vision of converged governance controls.*

---

## 4. Discussion: Policy and Practice Implications

DAMA-DMBOK2 advocates systemic integration of governance, quality, security, and metadata management as the basis for reliable, auditable data practice (DAMA International, 2024, Ch. 3, §2.10–2.11, pp. 89–90; Ch. 12, §6, pp. 421–423). The following three recommendations convert the reviewed articles' insights into actionable policy and practice changes grounded in DAMA's governance framework.

---

### Recommendation 1: Mandate a Data Provenance Policy with Automated Lineage Capture

Zeng et al. (2025) demonstrate that layered provenance tools enable scalable root-cause analysis and incident response, meeting DAMA's baseline requirement for end-to-end lineage auditability (DAMA International, 2024, Ch. 12, §4.1, pp. 417–419).

**Actions:**
- Formally adopt a **Data Provenance Policy** within the Data Governance Framework
- Designate a named **Data Steward** accountable for lineage completeness
- Make automated provenance capture a **mandatory procurement requirement** for any new HR platform
- Incorporate lineage audit into **quarterly governance review cycles** (Ch. 3, §2.11, pp. 89–90; Ch. 12, §6.4, pp. 422–423)
- Evidence through audit artefacts inspectable by both internal governance bodies and external regulators

---

### Recommendation 2: Embed Real-Time Data Quality Drift Detection in Operational Pipelines

Kurian and Allali (2024) show that PSI drift metrics integrated directly into data pipelines bring DAMA's *"measurable improvement"* ethos to life (DAMA International, 2024, Ch. 13, §1.2, p. 428; §1.3.4, pp. 434–436; §2.7.2, pp. 446–447).

**Actions:**
- Incorporate **PSI-based drift alerts** as a standard monitoring control in all HR data pipelines
- Define alert thresholds collaboratively with data stewards
- Document escalation paths in a **Data Quality Management procedure**
- Ensure alerts trigger a **documented remediation workflow** owned by a named data steward
- Log all outcomes in the organisation's **data quality register**, closing the detection-to-resolution loop that Kurian and Allali identify as a remaining gap (Ch. 13, §1.3.4, pp. 434–436)

---

### Recommendation 3: Implement DLT-Backed Compliance Controls with Explicit Role Assignment

Zichichi et al. (2022) illustrate that DLT and blockchain methods can secure audit records and compliance at scale (DAMA International, 2024, Ch. 7, §1.2.2, p. 214; §2.3.5.4, pp. 244–245; §6.1, p. 252).

**Actions:**
- Formalise data controller and processor role assignments in a **RACI matrix** (Responsible, Accountable, Consulted, Informed), addressing the role ambiguity Zichichi et al. identify (Ch. 3, §1.3.3, p. 77)
- Define a **Data Subject Rights Procedure** specifying how the *'right to erasure'* is handled within immutable ledger architectures, including off-chain deletion protocols
- Conduct periodic compliance audits validating that DLT records are interpretable by governance teams as well as technical staff

---

### Ethical and Social Policy Obligations

Where drift detection or provenance tracking touches individual employee records, **transparency obligations under GDPR Articles 13–14** (European Parliament and Council, 2016) require that employees are informed about automated processing.

> 🔒 Policy must mandate a **Data Subject Impact Assessment** prior to deploying any new monitoring tool (DAMA International, 2024, Ch. 7, §2.1.2, pp. 236–237), and automated governance systems must be subject to periodic **ethical review** assessing whether their operation remains proportionate, transparent, and fair from the perspective of affected employees.

---

### Barriers, Scalability and Further Research

DAMA identifies cultural inertia as a fundamental barrier to governance maturity, emphasising that:

> *"culture can derail any strategy"*
> — DAMA International (2024, Ch. 3, §1, p. 70)

Specific barriers include lack of awareness, lack of priority, and lack of leadership (Ch. 13, §1.3.5.1, p. 437; §5.2, pp. 461–462). Solutions must remain flexible and configurable rather than overly rigid (Ch. 4, §2.1.3, p. 114).

**Future research directions:**
- How to continuously harmonise technical lineage, data quality, and compliance controls when regulatory and risk factors are in flux (Ch. 13, §6, pp. 462–464; Ch. 12, §5.2, pp. 420–421)
- Automated remediation pipelines that bridge the detection-to-resolution gap identified across all three articles
- Cross-jurisdictional governance frameworks for organisations operating across multiple GDPR-equivalent regimes

---

## 5. Conclusion

The three reviewed articles serve as proof points for DAMA's vision: the integration of provenance, quality monitoring, and enforceable controls is both **achievable** and **urgently needed** for regulatory and organisational trust.

| Article | Core Contribution | DAMA Gap Addressed | Remaining Gap |
|---|---|---|---|
| Zeng et al. (2025) | Automated, low-overhead provenance capture | Lineage & metadata (Ch. 12) | No policy/stewardship integration |
| Zichichi et al. (2022) | DLT-enforced governance controls | Security & compliance (Ch. 7) | Erasure, role ambiguity |
| Kurian & Allali (2024) | Real-time PSI drift detection | Data quality (Ch. 13) | No automated remediation |

Lasting impact requires bridging culture, integration, and continuous improvement gaps (DAMA International, 2024, Ch. 3, §4.1, p. 96; §2.9, pp. 87–88; Ch. 7, §6, pp. 252–253). For organisations managing sensitive HR data, DAMA-aligned governance must transition from theory to standard operational practice — while ensuring that **the rights and interests of the individuals whose data underpins these systems are placed at the centre of every governance decision**.

---

## References

DAMA International (2024) *DAMA‑DMBOK: Data Management Body of Knowledge*. 2nd edn., revised. Basking Ridge, NJ: Technics Publications.

European Parliament and Council (2016) 'Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data (General Data Protection Regulation)', *Official Journal of the European Union*, L119, pp. 1–88. Available at: http://data.europa.eu/eli/reg/2016/679/oj (Accessed: 17 November 2025).

Kurian, J.F. and Allali, M. (2024) 'Detecting drifts in data streams using Kullback-Leibler (KL) divergence measure for data engineering applications', *Journal of Data, Information and Management*, 6(3), pp. 207–216. doi: [10.1007/s42488-024-00119-y](https://doi.org/10.1007/s42488-024-00119-y) (Accessed: 28 February 2026).

Zeng, Q., Wu, L., Hou, K., Leng, X. and Chen, Y. (2025) 'FaaSTracker: Efficient Cross‑Layer Provenance Tracking of Serverless Applications With Multi‑Source Correlation', *IEEE Transactions on Information Forensics and Security*, 20, pp. 12552–12565. doi: [10.1109/TIFS.2025.3634978](https://ieeexplore-ieee-org.libezproxy.open.ac.uk/document/11260472) (Accessed: 13 January 2026).

Zichichi, M., Ferretti, S., D'Angelo, G. and Rodríguez-Doncel, V. (2022) 'Data governance through a multi-DLT architecture in view of the GDPR', *Cluster Computing*, 25(6), pp. 4515–4542. doi: [10.1007/s10586-022-03691-3](https://doi.org/10.1007/s10586-022-03691-3) (Accessed: 28 February 2026).

---

*© 2026 Bashaar Dhoot. Written as part of M816 Data Management, The Open University.*
