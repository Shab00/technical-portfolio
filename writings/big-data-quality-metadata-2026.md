# Big Data's Challenge to Traditional Data Management: Quality, Optimisation, and Metadata at Scale

**Bashaar Dhoot** · M816 Data Management · The Open University · 2026

> *This article reviews three peer-reviewed articles addressing Big Data's impact on data quality management and metadata engineering, and evaluates their combined contribution against DAMA-DMBOK2. It proposes a phased, evidence-grounded roadmap for practitioners moving from periodic, manual quality controls toward operational, metadata-driven, and confidence-aware governance at scale.*

| Field | Detail |
|---|---|
| **Module** | M816 Data Management |
| **Author** | Bashaar Dhoot |
| **Student ID** | C2578958 |
| **Word Count** | ~2,013 |

**Articles reviewed:**
- Taleb et al. (2021) — Big Data Quality Management Framework (BDQMF)
- Ardagna et al. (2018) — Confidence/Cost/Time (CCT) model for quality assessment at scale
- Edara & Pasumansky (2021) — Big Metadata: when metadata is Big Data

---

## Table of Contents

1. [Key Characteristics of Big Data and Relevance to Data Management](#1-key-characteristics-of-big-data)
2. [Article Summaries](#2-article-summaries)
3. [Comparison and Evaluation Against DAMA-DMBOK2 Knowledge Areas](#3-comparison-and-evaluation)
4. [Policy and Practice Implications](#4-policy-and-practice-implications)
5. [Conclusion](#conclusion)
6. [References](#references)

---

## 1. Key Characteristics of Big Data

Big Data is commonly characterised using "V" dimensions. DAMA-DMBOK2 describes the classic three — Volume, Velocity, and Variety — and extends these with additional dimensions including Veracity and factors such as Volatility and Viscosity (DAMA International, 2024, Ch. 14, §1.3.3).

Each dimension shifts the emphasis of data management in a distinct way:

| Dimension | Primary Data Management Impact |
|---|---|
| **Volume** | Storage layout, partitioning, and compute/I-O efficiency move to the foreground (Data Architecture and Storage) |
| **Velocity** | Ingestion patterns must support rapid loading and timely quality controls; batch-window quality assessment becomes infeasible |
| **Variety** | Integration and metadata responsibilities expand — structures can be inconsistent across and within datasets |
| **Veracity** | Stronger provenance, profiling, and governance are needed to preserve trust in heterogeneous pipelines |
| **Value** | Data without a clear use case accumulates processing and governance cost without commensurate benefit |

In this article, **"impact" on DAMA-DMBOK knowledge areas** means changes to three things:
1. Required deliverables and artefacts
2. Control activities and metrics
3. Enabling architecture and tooling needed to make governance and assurance feasible at scale

DMBOK links Big Data pressures to practices such as ELT (Ch. 14, §1.3.4), services-based architectures with batch/speed/serving layers (Ch. 14, §1.3.7), and ingestion-time metadata capture and profiling to prevent data lakes from becoming *"data swamps"* (Ch. 14, §1.2; §1.3.6; §2.3). The three reviewed articles extend this guidance in complementary directions.

---

## 2. Article Summaries

### Article 1 — Taleb et al. (2021)

**Big Data Quality Framework: A Holistic Approach to Continuous Quality Management**
*Journal of Big Data, 8(1), p.76. doi:10.1186/s40537-021-00468-0*

> 📰 *Published in the* **Journal of Big Data** (Springer) — a peer-reviewed open-access journal covering Big Data research across computational, statistical, and applied domains.

Taleb et al. argue that traditional data quality approaches transfer poorly to Big Data because sources are heterogeneous, high-volume, and expensive to assess and cleanse. Quality is routinely treated as a one-off pre-processing task; Big Data environments require assessment and enforcement **throughout the entire data lifecycle**.

**The Big Data Quality Management Framework (BDQMF)** is organised around a **Data Quality Profile (DQP)** — a persistent, machine-readable artefact updated as data moves through the lifecycle:

```
Acquisition → Profiling → Exploratory Assessment → Quantitative Evaluation
      ↑                                                        │
      └──────────── Monitoring / Drift Detection ──────────────┘
                         (DQP updated continuously)
```

The DQP captures:
- Source/domain information and quality requirements
- The evaluation scheme (DQES): which attributes, dimensions, and metrics are assessed
- Historical quality scores
- Quality rules and pre-processing actions selected to improve quality

Scalability is primarily achieved through **sampling** (including Bag of Little Bootstraps / BLB). DQP and DQES artefacts are stored in machine-readable formats (XML/JSON) in a governed repository, enabling reuse across datasets and domains.

**Implementation approach:** Spark/Hadoop ecosystems with DQP artefacts in version-controlled repositories.

**Limitation:** Primarily architectural and implementation-oriented rather than validated across multiple real-world organisational deployments. Deeper qualitative assessment (particularly for unstructured data) is identified as future work.

---

### Article 2 — Ardagna et al. (2018)

**Context-Aware Data Quality Assessment for Big Data**
*Future Generation Computer Systems, 89, pp.548–562. doi:10.1016/j.future.2018.07.014*

> 📰 *Published in* **Future Generation Computer Systems** (Elsevier) — a peer-reviewed journal covering distributed systems, cloud computing, and large-scale data management.

Ardagna et al. address the operational reality that **full data quality scans are infeasible at Big Data scale**. Quality assessment becomes an approximation problem: assessments are performed on a data subset, and the resulting quality measures must carry an explicit **confidence factor** indicating their reliability for the intended use.

**The Confidence/Cost/Time (CCT) model:**

```
User requirements
       │
       ▼
  CCT Optimiser ──► selects: sample fraction, execution mode, resource allocation
       │
       ▼
  Assessment Output: { quality_score, confidence, cost, elapsed_time }
```

Three optimisation scenarios are supported:
1. Maximise confidence (given a time/budget ceiling)
2. Minimise time (given a minimum confidence floor)
3. Minimise budget (given minimum confidence and time constraints)

**Evidence base:** Experiments on real smart-city data (bus ticket validations) executed with Spark on Microsoft Azure. A regression-based runtime model (support vector regression) achieved approximately 7% mean absolute percentage error for runtime prediction.

**Key finding:** Sampling affects different DQ dimensions differently — completeness responds differently to sampling than uniqueness, for example. Practitioners must understand which dimensions their sampling strategy can reliably assess.

**Limitation:** Single case study; primarily simple random sampling, which may not generalise well to skewed datasets or rare-event quality issues.

---

### Article 3 — Edara and Pasumansky (2021)

**Big Metadata: When Metadata is Big Data**
*Proceedings of the VLDB Endowment, 14(12), pp.3083–3095. doi:10.14778/3476311.3476385*

> 📰 *Published in* **PVLDB** — the Proceedings of the Very Large Data Bases Endowment, one of the premier venues for database systems research.

Edara and Pasumansky make a fundamental argument: **in large cloud data warehouses, metadata itself can reach terabyte scale and cannot be treated as a small, centralised catalogue**. Traditional designs trade off:

- **Rich block-level metadata co-located with data** → expensive to access during query planning
- **Small, centralised metadata state** → fast access but limited scalability

The authors demonstrate that this trade-off is **not inherent** — metadata can be managed using the same distributed data-management techniques used for data.

**BigQuery's approach (CMETA):**

```
Physical block-level metadata
       │
       ▼
Stored as columnar system tables (CMETA)
       │
       ├── Updated via metadata change log (ACID, LSM-style compaction)
       │
       └── Integrated into query planning:
           planner rewrites queries as semi-joins against CMETA
           uses "falsifiable expressions" (min/max, null counts, bloom filters)
           for partition/block elimination
```

**Key insight:** Storage organisation (partitioning, clustering) and fine-grained metadata determine what quality assurance is feasible. At scale, **storage format is a governance control**, not just a performance choice.

**Limitation:** Design presented in a proprietary BigQuery environment. Replication in open-source stacks requires substantial engineering or reliance on managed services with equivalent capabilities.

---

## 3. Comparison and Evaluation Against DAMA-DMBOK2 Knowledge Areas

Taken together, these papers support a unified argument: **DMBOK practices assuming full-data scans, small metadata catalogues, and predominantly manual quality gates are insufficient at Big Data scale**. Quality and metadata must be engineered as operational, queryable artefacts with explicit approximation, confidence, and continuous monitoring.

---

### 3.1 Data Quality (DMBOK Ch. 13) — Quality Becomes Persistent and Confidence-Aware

**Taleb** reframes quality work products as durable lifecycle artefacts. DQPs capture requirements, rules, historical scores, and monitoring outputs — making quality state *portable* and *continuously updated* rather than a one-time report. This aligns with DMBOK's emphasis on profiling and scorecards but extends it materially.

**Ardagna** operationalises the idea that many Big Data assessments will be sampled and therefore must be auditable via confidence, cost, and time metadata. Without this, quality scores are uninterpretable — a score of 97% completeness from a 10% sample has very different implications than the same score from a 95% sample.

> **Impact on DMBOK Ch. 13:** DQ deliverables should expand from periodic scorecards to **versioned, queryable DQPs per dataset** that store quality rules, thresholds, sampling method, confidence/error bounds, timestamps, and provenance links. This makes approximate assessments defensible and auditable.

---

### 3.2 Metadata Management (DMBOK Ch. 12) — Metadata Engineering Becomes a Scalability Requirement

**Edara and Pasumansky** demonstrate that as table width, block counts, and mutation history grow, metadata may itself reach terabyte scale. The implication is direct: metadata stores may require columnar layout, change logs, compaction, and distributed scan capability.

**Taleb**'s DQP proposal similarly treats quality metadata as a managed asset to be stored, versioned, queried, and reused — not a by-product of a profiling run.

> **Impact on DMBOK Ch. 12:** Metadata architecture patterns should explicitly include **"big metadata" designs** — columnar metadata tables, metadata change logs, compaction/merge processes — and define objective criteria for when centralised catalogues become bottlenecks (e.g., rising selective query latency, very wide tables with highly selective predicates).

---

### 3.3 Data Architecture and Storage (DMBOK Ch. 6/11) — Storage Choices Become Governance Controls

Edara's pruning depends on storage organisation (partitioning/clustering) and fine-grained metadata. Taleb and Ardagna reduce assessment cost by sampling rather than scanning — but sampling effectiveness depends on storage layout.

> **Impact on DMBOK Ch. 6/11:** Storage format, partitioning, and metadata capture should be treated as **control points co-designed with DQ and governance**, not solely as technical optimisation decisions. At Big Data scale, you cannot retrofit good metadata architecture.

---

### 3.4 Data Governance and Data Integration (DMBOK Ch. 3/8) — Formalising Provenance and Confidence

All three papers imply governance must formalise thresholds and evidence expectations:

- Taleb's DQPs make quality requirements explicit and versioned
- Ardagna shows assessment outputs must include confidence to be auditable
- Edara shows metadata provides operational evidence (e.g., *"why did my query scan 10TB?"*) and enables accountability of architectural decisions

> **Impact on DMBOK Ch. 3/8:** Governance should mandate **minimum confidence requirements by use case**, require provenance completeness metrics, and integrate DQP approval into change control. This ensures releases and analytical decisions remain auditable and defensible.

---

### Comparative Summary

| Dimension | Taleb et al. (2021) | Ardagna et al. (2018) | Edara & Pasumansky (2021) |
|---|---|---|---|
| **Core contribution** | Lifecycle DQ framework with persistent DQPs | Confidence/Cost/Time optimisation for sampled assessment | Distributed metadata architecture for scale |
| **Evidence type** | Architectural + Spark/Hadoop implementation | Experiments on real smart-city data (Azure/Spark) | Production BigQuery workload observations |
| **DMBOK strength** | Ch. 13 (DQ lifecycle) | Ch. 13 (DQ metrics) | Ch. 12 (Metadata architecture) |
| **Primary limitation** | Limited real-world validation; unstructured data out of scope | Single case study; simple random sampling | Proprietary BigQuery environment |
| **Complementary relationship** | Defines *what* quality artefacts to persist | Defines *how* to make assessments auditable | Defines *how* metadata must scale |

---

### Shared Limitations and Research Gaps

None of the three papers provides a **streaming-first quality method** for low-latency environments. Practical patterns for extending DQPs and confidence logic to streaming pipelines — such as HyperLogLog sketches, windowed approximate aggregations, or reservoir sampling — are not addressed and represent a meaningful gap for practitioners.

Edara's approach assumes **metadata correctness**. "Metadata QA" — verifying that metadata accurately represents the data it describes — is therefore a risk area not covered in the paper. Incorrect metadata can cause faulty pruning decisions with serious consequences for both performance and governance.

---

## 4. Policy and Practice Implications

The three articles support a **phased adoption** in which changes are explicitly traceable to the research contributions rather than generic best practice claims.

---

### Phase 1 — Immediate (0–3 months)

**Action 1: Make confidence mandatory for all DQ results** *(Ardagna et al.)*

All sampled quality assessments must record:
- Sampling method (simple random, stratified, BLB)
- Sample size and fraction
- Confidence interval or error bounds
- Timestamp and provenance link

**Owner:** Data Quality Lead  
**KPI:** 100% of DQ assessments include confidence metadata before being used in decisions

**Action 2: Baseline ingestion metadata capture** *(Edara & Pasumansky)*

Capture low-cost, per-column statistics at ingestion:
- Null percentage
- Approximate distinct count
- Min/max (where meaningful)
- Ingest timestamp
- Source identifier

Register these in the metadata catalogue to support monitoring and selective processing.

**Owner:** Data Steward  
**KPI:** Ingestion metadata present for ≥ 95% of new datasets within 4 weeks

---

### Phase 2 — Medium Term (3–12 months)

**Action 3: Pilot DQPs for priority datasets** *(Taleb et al.)*

Create a DQP per migration-critical or analytically important dataset that stores:
- Quality requirements and thresholds
- Rule catalogue (owner, severity, logic, remedial steps)
- Evaluation scheme (which dimensions, which metrics)
- Score history (timestamped)
- Monitoring outcomes and drift alerts

Integrate DQP checks into CI/CD so low-confidence or out-of-threshold results **block promotion** to production.

**Owner:** Data Quality Lead  
**KPI:** DQP in place for ≥ 80% of critical datasets; CI/CD integration blocking at least one promotion per sprint on average

**Action 4: Calibrate standard assessment modes** *(Ardagna et al.)*

Define three execution modes based on CCT experiments:

| Mode | Use case | Sample fraction | Time ceiling |
|---|---|---|---|
| **Fast preview** | Exploratory/ad hoc | ~10% | Minutes |
| **Standard** | Routine pipeline check | ~40–60% | < 1 hour |
| **Full audit** | Regulatory / pre-release | ≥ 95% | Uncapped |

Document the confidence bounds for each mode by dimension.

**Owner:** Data Quality Lead / Architecture team  
**KPI:** All production DQ reports specify which mode was used and resulting confidence bounds

---

### Phase 3 — Longer Term (12+ months, only if justified by scale)

**Action 5: Introduce metadata acceleration when objective thresholds are met** *(Edara & Pasumansky)*

Adopt a managed service or distributed metadata design (CMETA-like outcomes) only if:
- Selective query latency is measurably rising with table growth
- Tables are very wide (hundreds of columns) with highly selective predicates
- Metadata access is identified as a bottleneck via query profiling

> ⚠️ Do not adopt distributed metadata complexity prematurely. Use objective triggers, not scale anxiety.

**Owner:** Data Architect  
**KPI:** Decision documented with supporting query profiling evidence; implemented only after threshold is demonstrably crossed

---

### Application to CityPark

For an organisation at CityPark's current scale, these changes can be introduced **without big-platform investment**:

```
Now:      Ingestion-time profiling + confidence metadata for all DQ assessments
Next:     DQPs as governed artefacts alongside lineage/mapping evidence (E012/E021/E027)
Later:    Metadata acceleration only if growth produces real latency/cost issues
```

This preserves auditability and quality rigour while avoiding unnecessary engineering overhead — consistent with DMBOK's guidance on proportionate, scalable governance.

---

## Conclusion

Big Data shifts DMBOK practice from **periodic, manual, and full-scan assumptions** toward **operational, metadata-driven, and often probabilistic controls**.

| Article | Core shift enabled |
|---|---|
| Taleb et al. (2021) | Quality state becomes a persistent, versioned lifecycle artefact — not a one-time report |
| Ardagna et al. (2018) | Quality assessment becomes explicitly cost/time/confidence-aware — auditable even when approximate |
| Edara & Pasumansky (2021) | Metadata must scale and can directly accelerate query processing, pruning, and debuggability |

Together with DMBOK Chapter 14, these ideas support a pragmatic roadmap: **capture ingestion-time metadata and confidence metadata now; pilot DQPs and cost-optimised assessment modes next; adopt "big metadata" acceleration only when volumes and query patterns justify it**.

The underlying principle is consistent across all three papers: at Big Data scale, governance must be engineered into the data architecture from the start — not applied afterward.

---

## References

Ardagna, D., Cappiello, C., Samá, W. and Vitali, M. (2018) 'Context-aware data quality assessment for big data', *Future Generation Computer Systems*, 89, pp.548–562. doi:10.1016/j.future.2018.07.014.

DAMA International (2024) *DAMA-DMBOK: Data Management Body of Knowledge*. 2nd edn., revised. Basking Ridge, NJ: Technics Publications.

Edara, P. and Pasumansky, M. (2021) 'Big Metadata: When Metadata is Big Data', *Proceedings of the VLDB Endowment*, 14(12), pp.3083–3095. doi:10.14778/3476311.3476385.

European Parliament and Council (2016) 'Regulation (EU) 2016/679 — General Data Protection Regulation', *Official Journal of the European Union*, L119, pp.1–88. Available at: http://data.europa.eu/eli/reg/2016/679/oj (Accessed: 17 November 2025).

Taleb, I., Serhani, M.A., Bouhaddioui, C. and Dssouli, R. (2021) 'Big data quality framework: a holistic approach to continuous quality management', *Journal of Big Data*, 8(1), p.76. doi:10.1186/s40537-021-00468-0.

---

*© 2026 Bashaar Dhoot. Written as part of M816 Data Management, The Open University.*
