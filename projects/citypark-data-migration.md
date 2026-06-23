# CityPark HR Data Migration: A Data Governance Case Study

**Bashaar Dhoot** · BSc Computing & IT · MSc Data Management · The Open University

> *This article documents a live data governance project carried out between October 2025 and March 2026, submitted across three assessed assignments for M816 Data Management. It covers migration planning, GDPR compliance assessment, and the operationalisation of four DAMA-DMBOK2 knowledge areas against a real (anonymised) HR system migration. The CityPark organisation and all employee data referenced are anonymised or synthetic.*

| Field | Detail |
|---|---|
| **Module** | M816 Data Management — TMA 01, 02 & 03 |
| **Student ID** | C2578958 |
| **Period** | October 2025 – March 2026 |
| **Total word count** | ~5,400 across three submissions |

---

## Table of Contents

1. [The Problem: What CityPark Was Actually Trying to Do](#1-the-problem)
2. [GDPR Compliance Assessment](#2-gdpr-compliance-assessment)
3. [Knowledge Area 1 — Data Integration & Interoperability](#3-data-integration--interoperability)
4. [Knowledge Area 2 — Data Quality Management](#4-data-quality-management)
5. [Knowledge Area 3 — Metadata Management](#5-metadata-management)
6. [Knowledge Area 4 — Data Security Management](#6-data-security-management)
7. [Overall Reflection](#7-overall-reflection)
8. [References](#references)

---

## 1. The Problem

### Organisation and Context

CityPark is a medium-to-large operational unit within a municipal authority managing multiple public green spaces across North London. It runs its own local HR for estate-based and office staff — rangers, grounds operatives, and office personnel — while sharing HR platforms with the central organisation.

The workforce spans field and office roles, which means leave data feeds both **rostering** (shift-based operational cover) and **payroll** (correct pay calculations). Getting this data right is not a reporting concern — it is an operational one. An incorrect leave balance causes a wrong payslip. A missed absence code causes a rostering gap.

### The Migration

CityPark was migrating holiday and absence bookings from a legacy system (`oldBooking`) to a modern platform (`newBooking`). The project scope covered:

- Exporting historical and active booking records
- Mapping legacy absence codes and leave-balance fields to the new schema
- Preserving an auditable trail of all changes
- Feeding downstream payroll and rostering systems without introducing errors

The cutover was delayed and ultimately completed in January 2026.

### Why This Was Hard

The migration looked narrow in technical scope — it was a dataset migration, not an application rebuild. The difficulty was entirely in the data itself:

| Risk | Detail |
|---|---|
| Inconsistent absence codes | Legacy codes mapped ambiguously to new categories |
| Duplicate / stale records | Potential for incorrect leave balances post-cutover |
| No authoritative employee identifier | No single agreed key across HR and payroll |
| Changed rounding and carryover rules | Historical rules differed from current rules |
| Undocumented test/staging exports | Privacy and auditability exposure in non-production environments |

### Target Outcome

> Avoid payroll errors caused by the migration and complete signed reconciliation of key totals within 48 hours of cutover.
>
> **Acceptance criteria:** reconciliation match ≥ 99.9% for key totals; ≥ 99% of records pass automated schema checks.

### Scope Boundaries

- **In scope:** holiday bookings only; anonymised employee identifier, absence code list, leave balances, booking records (dates/durations), manager approvals, timestamps and audit fields
- **Systems:** `oldBooking` → `newBooking` → payroll interface
- **Out of scope:** detailed payroll reconciliation; application functionality testing

---

## 2. GDPR Compliance Assessment

> *Assessment limited to the holiday booking migration. Evidence: manager permission and interview notes (E010, E011); mapping snapshot (E012); RoPA (E013).*

Before any technical work could begin responsibly, a structured compliance assessment was required. The migration touches personal data — employee identifiers, absence reasons, leave balances — and potentially special-category data (health-related absence codes). Below is a principle-by-principle assessment of CityPark's position at project start.

---

### Principle 1 — Fairness, Lawfulness and Transparency

**Assessment: Partially compliant**

Office staff had received briefings. Field staff had only a single demo and limited intranet access. No migration-specific privacy notice had been issued.

Lawful basis appeared present for operational processing, but transparency was inconsistent across the workforce.

**Actions taken / recommended:**
- Publish a short migration notice (purpose, lawful basis, contact) via multiple channels — email, handout, team meeting — and log publication
- Record staff Q&A attendance in the Evidence Log to demonstrate outreach
- Target: notice published ≥ 7 days before cutover

---

### Principle 2 — Purpose Limitation

**Assessment: Largely compliant; risk of purpose creep**

Exports were limited to leave management, payroll, and rostering. However, export purposes were not consistently recorded, and ad-hoc staging copies created risk of data being used beyond its original purpose.

**Actions taken / recommended:**
- Add `export_purpose` and `approved_by` columns to the mapping sheet; require manager approval for any alternative use (update E012)
- Log every export reason and retention period in the Evidence Log

---

### Principle 3 — Data Minimisation

**Assessment: Partial compliance**

Internal test files still included unnecessary identifiers and historical data beyond what was needed for functional testing.

**Actions taken / recommended:**
- Limit test extracts to minimal pseudonymised fields: `employee_token`, `booking_from`, `booking_to`, `absence_code`, `duration`, `status`
- Require written justification and manager sign-off for full extracts; record exceptions in Evidence Log
- Delete staging/test extracts promptly (≤ 7 days) and log deletions

---

### Principle 4 — Accuracy

**Assessment: Data quality moderate; unresolved issues present**

Legacy codes, duplicate bookings, and stale records existed. Planned quality checks were not yet complete at project start.

**Actions taken / recommended:**
- Run basic profiling (counts, nulls, top codes) and produce a profiling report
- Apply documented correction rules (code mapping, rounding) and retain before/after snapshots
- Perform sample pre/post reconciliation during dress rehearsals; require remediation for discrepancies above tolerance

---

### Principle 5 — Storage Limitation

**Assessment: Risk of unnecessary retention**

No consistent retention rules existed for temporary migration files. Ad-hoc staging copies were noted.

**Actions taken / recommended:**
- Define and enforce a retention policy for test/staging files (suggest ≤ 7 days)
- Record deletions in Evidence Log; retain master records (mapping, reconciliation) as permanent audit artefacts

---

### Principle 6 — Integrity and Confidentiality

**Assessment: Risky without documented controls**

Transfer and storage practices were not consistently documented. Screenshot restrictions were in place, but transfer methods were unclear.

**Actions taken / recommended:**
- Use encrypted transfers (SFTP/TLS) and encryption at rest for staging; restrict access via RBAC and log export/open events
- Document controls in the cutover checklist; confirm transfer method, encryption, and access list signed off before cutover

---

### Principle 7 — Accountability

**Assessment: Partially compliant — ownership exists, documentation incomplete**

Managerial agreement to anonymisation existed, but formal privacy records and sign-offs were missing.

**Actions taken / recommended:**
- Produce a one-page RoPA (E013) and a short privacy note; collect signed approvals and retain in the Evidence Log
- Route residual risks to the privacy reviewer for sign-off before live cutover

---

### Compliance Summary

| Principle | Status at Start | Priority Actions |
|---|---|---|
| Fairness, Lawfulness, Transparency | ⚠️ Partial | Publish staff notice ≥ 7 days before cutover |
| Purpose Limitation | ✅ Largely compliant | Add `export_purpose` column to mapping sheet |
| Data Minimisation | ⚠️ Partial | Enforce pseudonymised-only test extracts |
| Accuracy | ⚠️ Moderate | Run profiling; complete quality checks |
| Storage Limitation | ❌ Gap | Define and enforce ≤ 7 day retention for test files |
| Integrity & Confidentiality | ❌ Gap | Document encrypted transfer controls |
| Accountability | ⚠️ Partial | Complete RoPA, sign-offs, Evidence Log |

> **Overall:** CityPark's migration was broadly lawful for its stated operational purposes, but had meaningful gaps in transparency, minimisation, retention, and documented controls. The immediate priorities were clear and actioned in subsequent project phases.

---

## 3. Data Integration & Interoperability

> *DAMA-DMBOK2, Ch. 8 — covered in TMA 02*

### Why This Knowledge Area Applied

DMBOK2 defines Data Integration as *"the movement and consolidation of data within and between data stores, applications, and organisations"* and Data Interoperability as *"the ability for multiple systems to communicate effectively"* (DAMA International, 2024, Ch. 8).

CityPark's migration was, fundamentally, an integration and interoperability problem. Booking records had to be transformed, semantically aligned, and consumed by payroll and rostering systems without causing exceptions. The risk was not in `newBooking`'s functionality — it was in **transformation errors that broke dependent downstream operations**.

```
oldBooking ──[extract]──► Staging ──[transform + validate]──► newBooking
                                                                    │
                                              ┌─────────────────────┤
                                           Payroll            Rostering
```

### Design Decisions

| Decision | Choice | Rationale |
|---|---|---|
| Initial conversion | Batch ETL | Auditability — full snapshot, inspectable at rest |
| Delta updates | Micro-batch / CDC | Low latency for ongoing changes after cutover |
| Code domain | Canonical model | Reduce semantic mismatch across consumers (DMBOK Ch. 8, §1.3.5, p. 267) |
| Acceptance gates | Pre-promotion DQ checks | Block bad data before it reaches downstream systems |

The canonical absence-code domain was the central design artefact: a single, governed code list that both `oldBooking` mappings and `newBooking` consumers resolved against, eliminating point-to-point semantic negotiation.

### The DMBOK Lifecycle Applied

**Phase 1 — Plan & Analyse**

Requirements capture covered formats, SLAs, retention periods, and lawful bases. Data discovery and metadata scans were run before design began — the principle being: *surface semantic and quality issues before they become transformation bugs* (DMBOK Ch. 8, §§2.1.2–2.1.4, pp. 274–275).

Outcomes: constraint register, traceable lineage, RoPA (E011, E013).

**Phase 2 — Design**

Canonical model designed for `absence_code` as the priority CDE. Interface contracts and schema definitions written. Orchestration design included explicit go/no-go gates tied to numeric thresholds.

Outcomes: `mapping_master_v1_20251121.xlsx` with rationale and owners (E012); orchestration notes (E000).

**Phase 3 — Develop**

ETL/ELT pipelines implemented. Contract tests built into CI for both syntactic and semantic validation. Mapping unit tests written and run. A **provenance sidecar generator** was implemented to attach W3C PROV-compatible metadata to each staging load (E021).

Key outcome: CI contract tests blocked a semantic error — legacy code `AB123` was unmapped and would have silently misclassified a leave type in payroll. The CI block forced resolution before staging.

**Phase 4 — Implement & Monitor**

Two dress rehearsals (DR1, DR2) were run with iterative reconciliation and variance analysis:

| Rehearsal | Schema Pass Rate | Reconciliation Match | Status |
|---|---|---|---|
| DR1 | 96.2% | 99.72% | ❌ Below threshold — identity linkage and edge codes |
| DR2 | ≥ 99.0% | ≥ 99.9% | ✅ Acceptance criteria met |

Remediation tickets from DR1 were tracked in E019; fixes validated in DR2 (E017, E018).

### Limitations

**Identity linkage** was the most significant problem. The absence of an authoritative employee key across HR and payroll required manual adjudication and probabilistic matching, which introduced variance in DR1 and delayed the schema pass rate improvement.

**Consumer contract testing** was not automated at the start. The lack of consumer-side semantic assertions meant mismatches were detected late in the cycle, after staging rather than in CI.

**Hub overhead**: the canonical model introduced latency in some flows. For very low-latency consumers, an evented, schema-on-write approach with consumer-specific views may be more appropriate — a trade-off DMBOK acknowledges (Ch. 8, §1.3.6.2, pp. 267–268).

### Lessons Learned

1. **Profile before you design.** Assumptions about legacy data are always wrong in at least one significant way. Early profiling in this project identified edge codes and identity issues that would have caused DR1 to fail completely if discovered later.
2. **Treat mappings as governed artefacts, not spreadsheets.** The canonical CDE registry with approval workflows reduced transformation churn and provided an auditable trail of every change.
3. **Provenance from staging onwards.** W3C PROV sidecars captured at ingestion materially reduced investigation time during reconciliation — particularly for identity-linkage anomalies.

---

## 4. Data Quality Management

> *DAMA-DMBOK2, Ch. 13 — covered in TMA 02*

### Why This Knowledge Area Applied

Correctly integrated records can still fail downstream if they are incomplete, inaccurate, inconsistent, duplicated, or out of date. DMBOK2 defines Data Quality as fitness for purpose across measurable dimensions (DAMA International, 2024, Ch. 13).

For CityPark, poor data quality in the absence/booking dataset had a direct and traceable path to operational harm: payroll errors, incorrect leave balances, rostering conflicts, and employee relations issues.

### Quality Dimensions Targeted

These were selected from DMBOK2's common DQ dimensions (Ch. 13, Table 29) based on their operational impact for this dataset:

| Dimension | Why It Mattered for CityPark |
|---|---|
| **Validity** | Code domain conformity — legacy codes must map to valid `newBooking` values |
| **Completeness** | Mandatory payroll and rostering fields must be populated |
| **Referential integrity** | Every booking must link to a valid employee record |
| **Uniqueness** | Duplicate bookings would produce incorrect leave balance totals |
| **Timeliness / currency** | Effective dates must be accurate for rostering |
| **Reasonableness** | Non-overlapping bookings; non-negative balances |

### Baseline Profile

Profiling of pseudonymised extracts identified the starting position before any remediation:

| Issue | Baseline (DR1) |
|---|---|
| Null `employee_token` values | ~2.3% of records |
| Duplicate booking groups | ~0.9% of records |
| Unmapped legacy codes | 3 codes (including `AB123`) |

These baselines informed prioritisation and set the remediation agenda.

### The DQ Lifecycle Applied

Following a plan → do → check → act cycle (DMBOK Ch. 13):

**Plan — DQ Framework and CDE Definition**

Six priority CDEs were identified: `employee_token`, `absence_code`, `booking_from`, `booking_to`, `leave_balance`, `status`. A rule catalogue was produced with each rule assigned an owner, severity level, executable validation logic, and remedial steps (E012).

**Do — Rule Implementation and Automation**

Rules were implemented as executable checks in ETL pre-flight and CI pipelines:
- Domain validity (absence codes against canonical list)
- Mandatory completeness (required payroll/rostering fields)
- Referential integrity (employee linkage)
- Deduplication
- Timeliness checks (effective date ranges)
- Reasonableness aggregates (non-negative balances, non-overlapping bookings)

Rules were versioned as metadata. Failures triggered Statistical Process Control (SPC) alarms and automated remediation tickets.

**Check — Rehearsal Scorecard**

| Rule Category | DR1 Pass Rate | DR2 Pass Rate |
|---|---|---|
| Overall automated DQ | 96.2% | ✅ ≥ 99.0% |
| Reconciliation match | 99.72% | ✅ ≥ 99.9% |
| Remediation tickets opened | 12 | All closed with documented fixes |

**Act — Prevention and Upstream Controls**

Where feasible, preventive measures were implemented to stop defects entering the pipeline rather than catching them downstream: entry pick lists for absence codes, supplier DQ reviews, upstream validation rules. This reduced recurring defects and improved first-time pass rates (E014, E026).

### Limitations

- **Batch profiling**: early reliance on batch snapshots rather than near-real-time monitoring limited early drift detection
- **CDE register formalisation**: the register was not fully formalised at project start, which slowed prioritisation and root cause analysis in DR1
- **Corrective rather than preventive**: some rules had to be applied correctively because upstream systems lacked enforced entry controls — a structural gap, not a project failure

### Planned Improvements

| Improvement | Owner | Timeline | KPI |
|---|---|---|---|
| Automated DQ dashboard + SPC charts integrated with incident management | Data Quality Lead | 4 weeks | Issues detected within 24h; MTTR ≤ 48h |
| Formalise CDE register + add regression tests | Data Steward | 3 weeks | ≥ 60% reduction in remediation tickets by next rehearsal |
| Shift left: entry pick lists, upstream validation, authoritative identity | Business Process Lead & Data Steward | 6 weeks | `employee_token` nulls ≤ 0.5%; duplicate bookings ≤ 0.1% |
| Maintain reconciliation ≥ 99.9% at cutover | Operations Lead | Ongoing | Zero high-severity exceptions |

---

## 5. Metadata Management

> *DAMA-DMBOK2, Ch. 12 — covered in TMA 03*

### Why This Knowledge Area Applied

DMBOK2 defines Metadata Management as *"planning, implementation, and control activities that enable access to high quality, integrated metadata"* (DAMA International, 2024, Ch. 12, p. 396).

For this migration, metadata answered four practical questions:

1. **What** does each field mean?
2. **Where** did each record originate?
3. **How** were values transformed?
4. **Who** owns the definitions?

Without answers to these questions, semantic mismatch, opaque transformations, and untraceable lineage would have undermined the entire migration's auditability — and would have made any post-cutover incident impossible to investigate efficiently.

### Architecture Decision

A **pragmatic hybrid approach** was taken: an interim canonical mapping workbook (E012) backed by W3C PROV provenance JSON sidecars (E021) and a schema-registry export with lineage diagram (E027). The roadmap pointed to a managed catalogue (Apache Atlas or equivalent) post-migration, but the priority during migration was auditable artefacts delivered quickly.

This was a deliberate trade-off: Excel/mapping workbook lacks governed repository features — controlled access, scalable harvesting, search/UI — but delivers in days rather than weeks. DMBOK recommends a managed repository for scale (Ch. 12, §3); the interim approach accepted higher maintenance cost in exchange for delivery speed.

### Activities and Outcomes

**Strategy and requirements**

Metadata needs were elicited across two categories:
- *Business metadata:* definitions for `absence_code` and `leave_balance`; steward: Data Steward
- *Technical metadata:* schema compatibility, provenance completeness requirements; steward: Integration Lead

Metamodel scope recorded in the Evidence Log and RoPA (E000, E013); steward sign-offs and governance minutes in E025.

**Architecture and tooling**

`mapping_master_v1_20251121.xlsx` (E012) served as the canonical mapping and lightweight metadata catalogue. Schema registry snapshots and a sample lineage diagram (E027) enabled automated contract tests and schema validation in CI (E022).

**Create and maintain metadata**

Six priority CDE business glossary entries were produced. Code-map and transformation rules authored (E016). W3C PROV sidecars generated at each staging load (E021):

```json
{
  "provenance_id": "prov-20251202-0047",
  "ingest_timestamp": "2025-12-02T09:14:22Z",
  "pipeline_run_id": "run-dr1-batch-001",
  "transformation_id": "xform-absencecode-v2",
  "source_system": "oldBooking",
  "target_system": "newBooking"
}
```

These sidecars linked each staged record to a specific pipeline run and transformation version — enabling forensic reconstruction of any record's lineage.

**Query, report and analyse**

Lineage and impact queries were run before each dress rehearsal. Provenance sidecars were used to reconstruct record lineage during forensic verification exercises. Schema-compatibility tests (E027) and CI evidence (E022) supported go/no-go decisions.

Critically: provenance sidecars **materially reduced investigation time** during DR1, when identity-linkage failures were identified. Having a complete chain from source record → transformation → staging record → target meant the root cause was located in minutes rather than hours.

### Limitations

| Limitation | Impact |
|---|---|
| Interim Excel tooling | No governed repository features; higher maintenance; limited discovery |
| Six CDEs prioritised | Residual issues in DR1 from non-priority fields |
| Manual sidecar generation | Effort and staleness risk; partially mitigated by version control |

### Planned Improvements

| Improvement | Owner | Timeline | KPI |
|---|---|---|---|
| Pilot lightweight metadata catalogue (Apache Atlas or cloud equivalent) | Data Architect | 8 weeks | ≥ 80% migration assets discoverable |
| Automate harvesting from schema registry, ETL/CI logs and Git history | Integration Lead | 6 weeks | Metadata currency ≤ 48h for active assets |
| Complete business glossary; enforce steward approval workflow in Git | Data Steward | 4 weeks | 100% CDE coverage; zero unmapped production fields |

---

## 6. Data Security Management

> *DAMA-DMBOK2, Ch. 7 — covered in TMA 03*

### Why This Knowledge Area Applied

DMBOK2 defines Data Security Management as *"planning, development, and execution of security policies and procedures to provide proper authentication, authorisation, access, and auditing of data and information assets"* (DAMA International, 2024, Ch. 7, p. 209).

CityPark's booking dataset is personal data under GDPR. Absence reason codes may constitute **special-category data** (health-related). Mishandling this data creates regulatory exposure, legal liability, reputational damage, and — most tangibly — a breach of the trust of the employees whose data this is.

DMBOK's core message for security is that controls must be **measurable, auditable, and evidenced** — not just stated in a policy (Ch. 7, §2.2; §2.3.5.3.2).

### The Security Programme

A risk-based programme was implemented following the DMBOK lifecycle: identify and classify; define policy and standards; implement controls; manage third-party risk; monitor, audit, and rehearse (DMBOK Ch. 7, §2).

**Step 1 — Identify and Classify Sensitive Data**

Every migrated field was inventoried and assigned:
- Confidentiality category (PII, PHI proxy, business-critical)
- Regulatory classification
- Lawful basis (recorded in RoPA, E013)

Classification metadata drove masking, retention, and entitlement rules in staging and CI.

**Step 2 — Define Policy, Standards and Roles**

Migration-specific security standards were produced covering:
- RBAC/least privilege with CRUD matrices per role
- Non-production pseudonymisation requirements
- TLS/AES-256 encryption in transit and at rest
- Retention limit: ≤ 30 days for staging; deletion proof required
- KMS lifecycle and key rotation draft (E028)
- RACI linkage for all security roles

**Step 3 — Implement Technical and Operational Controls**

| Control | Implementation |
|---|---|
| **Pseudonymisation** | Sticky UUID tokens for staging/test extracts; provenance sidecars link tokens to pipeline runs without exposing identifiers |
| **Encryption** | TLS for transport; AES-256 at rest; backups encrypted; KMS policy specifying rotation, escrow, and split-admin procedures (E028) |
| **RBAC / privileged access** | Entitlement mapping from canonical workbook; access request workflow; quarterly entitlement reviews; pilot vault/PAM for privileged checkouts with sanitised logs (E029) |
| **Deletion proof** | Scripted secure deletion producing signed manifests and pre/post checksums (E024) |

**Step 4 — Manage Third-Party Risk**

A supplier SLA annex was negotiated requiring: provenance completeness, deletion evidence, right-to-audit clauses, and clearly scoped responsibilities for shared/cloud environments (E014, E026). Supplier obligations are contractually traceable to rehearsal evidence.

**Step 5 — Monitor, Audit and Rehearse**

- Tamper-evident audit logging integrated into all pipelines
- SIEM/DLP pilot deployed for staging and admin networks (E032)
- Tabletop exercise conducted: validated single-record lineage reconstruction using provenance sidecars
- Weekly metadata QA runs checked checksums and freshness (E037)
- Independent audit access enforced to prevent audit-log tampering

### Measured Outcomes

| Control | Evidence | Outcome |
|---|---|---|
| Pseudonymisation enforced | E021, E026 | No clear identifiers in staging throughout project |
| Deletion manifests produced | E024 | Auditable retention proof for all test extracts |
| CI/ETL enforcement | E022, E018, E019 | Fail → fix → pass traces for all rehearsal regressions |
| DR1 reconciliation | E017 | 99.72% match supporting acceptance thresholds |
| Tabletop exercise | E031 | Single-record lineage reconstruction validated; reduced MTTD/MTTR in exercises |

### Limitations and Critique

**KMS maturity**: Encryption was applied in transit and at rest, but formal key rotation, escrow, and audited key procedures were still draft at DR1. DMBOK is explicit that key lifecycle management is essential for long-term demonstrability (Ch. 7).

**Detection coverage**: CityPark lacked enterprise SIEM/DLP in production. Detection relied on CI/ETL logs and periodic review, limiting real-time detection. DMBOK emphasises monitoring and audit as core controls, not optional enhancements (Ch. 7, §2.3.5).

**Privileged credentials**: Service and shared accounts, combined with partial PAM adoption, reduced attribution and increased risk. PAM evidence remained at pilot level (E029).

### Planned Improvements

| Improvement | Owner | Timeline | KPI |
|---|---|---|---|
| KMS operationalisation | Security Lead | 6 weeks | Published key lifecycle + audited rotation |
| SIEM/DLP pilot and tuning | IT Security Lead | 8 weeks | Pilot connectors for ≥ 90% in-scope assets; actionable alerts |
| Privileged access vault and rotation | IT Ops/Security | 6 weeks | All privileged credentials vaulted; recorded emergency checkouts |
| Closeout tabletop actions + mandatory training | HR + Security | 4–6 weeks | 100% data handler completion; tracked action closure |

---

## 7. Overall Reflection

This project spanned seven months across planning, compliance assessment, two dress rehearsals, and live cutover. Looking back across all four knowledge areas, several things stand out.

### What Worked

**The iterative rehearsal model was the right call.** DR1 found real problems — a 3.8 percentage point gap in schema pass rate and identity-linkage failures that would have caused payroll errors at cutover. The gap between DR1 and DR2 was closed through documented remediation, not hope. That is what governance actually looks like in practice.

**Provenance sidecars paid back their investment.** The W3C PROV sidecar approach added implementation effort during the Develop phase. During DR1 forensics, it reduced root-cause investigation time from hours to minutes. In a live cutover with a 48-hour reconciliation window, that matters.

**Treating mappings as governed artefacts — not spreadsheets — changed the culture.** When the canonical mapping workbook had version control, named stewards, approval workflows, and `export_purpose` / `approved_by` columns, people stopped treating it as an informal working document. The quality of mapping decisions improved as a result.

### What I Would Do Differently

**Identity resolution needed to be resolved in Phase 1, not left as a DR1 finding.** The absence of an authoritative employee key was a known risk from the project's earliest scoping documents. It should have been a hard prerequisite for DR1 rather than a remediation item discovered during it. The cost of probabilistic linking and manual adjudication was significant.

**Consumer contract testing should have been in CI from day one.** The gap between what `newBooking` produced and what payroll expected was not caught until late in the cycle. Automated consumer semantic assertions in CI would have surfaced this in the Develop phase, not during rehearsals.

**The CDE register needed to be formalised before profiling, not after.** Profiling without a pre-agreed CDE register meant that some profiling findings did not have an obvious owner. Formalising the register first creates the accountability structure that makes profiling actionable.

### The Broader Lesson

The migration was narrow in technical scope and high in governance impact. That characterisation from the original scoping document proved accurate. The hard work was not in the ETL — it was in the alignment: getting HR, payroll, IT, and the privacy reviewer to agree on what each field meant, what quality looked like, and who was accountable for each part of the pipeline.

DMBOK2's value in this project was as a shared vocabulary and a structured checklist. Having a framework that names the gaps — metadata coverage, canonical modelling, CRUD matrices, provenance completeness — made it easier to have governance conversations with non-technical stakeholders, because the language was external rather than personal.

---

## References

DAMA International (2024) *DAMA-DMBOK: Data Management Body of Knowledge*. 2nd edn., revised. Basking Ridge, NJ: Technics Publications.

European Union (2016) 'Regulation (EU) 2016/679 of the European Parliament and of the Council of 27 April 2016 on the protection of natural persons with regard to the processing of personal data and on the free movement of such data (General Data Protection Regulation)', *Official Journal of the European Union*, L119, pp. 1–88. Available at: http://data.europa.eu/eli/reg/2016/679/oj (Accessed: 17 November 2025).

ICO (n.d.) *Guide to Data Protection*. Information Commissioner's Office. Available at: https://ico.org.uk/for-organisations/guide-to-data-protection/ (Accessed: throughout project).

W3C (2013) *PROV-Overview: An Overview of the PROV Family of Documents*. W3C Working Group Note. Available at: https://www.w3.org/TR/prov-overview/ (Accessed: throughout project).

---

*M816 Data Management, The Open University. Project period: October 2025 – March 2026. All organisation names and employee data are anonymised. © 2026 Bashaar Dhoot.*
