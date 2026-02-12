# 7006SCN Assignment Brief Summary (Apr 2026 – Dr K. Stamou)

**Module:** Machine Learning and Big Data (7006SCN)  
**Assignment:** Written – Apply Big Data & ML to a real-world problem (classification / regression / clustering)

---

## Submission

- **Due:** Thursday **03/03/2026**, 6pm UK time (24h grace for technical issues only).
- **Submit:** Single **Word** (preferred) or **PDF** via Aula before 18:00.
- **No extension** for this assessment.

## Deliverables (all referenced in the report)

1. **Report** – up to **6 A4 pages** (1500 words ±10%; state word count at end; if >2200 words, only first 2200 are read).
2. **Project repository** – zip file, link added in the report.
3. **Tableau Public workbook** – link added in the report.

---

## Task

- Choose a **real-world** classification, regression, or clustering problem and a **Big Dataset**.
- Apply a **minimum of FOUR** classification/regression/clustering techniques.
- Cover the full Big Data cycle: ingestion, preprocessing, ML, scalability, Tableau visualisation.

### Dataset rules

- Size **≥ 1 GB**.
- **> 10** columns/features (and target(s)).
- **NOT** from Kaggle. **NOT** the example datasets used in labs.
- Allowed: UCI, Data.gov, World Bank, AWS Open Data, Google Dataset Search, Hugging Face, etc.

---

## Technical requirements (from brief)

- **PySpark:** ingestion, storage (e.g. Parquet), partitioning, validation, broadcast joins, caching, Spark UI evidence.
- **MLlib:** at least **3** MLlib algorithms; compare with **sklearn** (single-node) baseline; CrossValidator; hyperparameter grid; model serialization.
- **Scalability:** strong scaling, weak scaling, bottleneck analysis, cost–performance.
- **Tableau:** at least **4** dashboards:
  1. Data quality & pipeline monitoring  
  2. Model performance & feature importance  
  3. Business insights & recommendations  
  4. Scalability & cost analysis  
  Plus: LOD expressions, parameters, annotations, export.

- **Evaluation:** train/validation/test split, cross-validation, bootstrap/statistical significance, business metrics.

---

## Report structure (brief outline)

- Abstract, Introduction (problem, research questions, significance of big data)
- Dataset overview & exploration (source, size, format, ethics, EDA)
- Big Data challenges (storage, compute, sampling)
- Methodology (preprocessing, splitting, model choice, metrics, compute)
- Results (experiments, performance comparison, visualisations, scalability)
- Discussion, Conclusions & future work
- References (APA/IEEE), Appendices (optional)
- **AI Use Declaration** (required – Amber category for AI use)

---

## Marking criteria

| Criterion | Weight |
|----------|--------|
| Data Engineering & Preprocessing | 20% |
| Scalable (Clustering/ML) Implementation | 30% |
| Model Evaluation & Selection | 20% |
| Visualization & Insight Generation | 20% |
| Academic Integrity & Documentation | 10% |

---

*Source: 7006SCN_CW_Brief_Apr2526_Official_Dr_KStamou.docx*
