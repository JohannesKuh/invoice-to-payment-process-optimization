# Invoice-to-Payment Process Optimization: Throughput & Vendor Prediction

Process mining (PM4Py) and machine learning (scikit-learn, XGBoost) applied to an SAP procurement event log of a large multinational company headquartered in the Netherlands ([BPI Challenge 2019](https://icpmconference.org/2019/icpm-2019/contests-challenges/bpi-challenge-2019/), 1,595,923 events across 251,734 cases) to discover the process, check conformance, analyze throughput and predict case-level throughput and vendor performance. The core analysis is extended by a social network analysis and object-centric process mining, and summarized in two Power BI reports.

## Executive Summary

- Applied process mining and predictive modeling to a real SAP procurement
  event log from a multinational company (BPI Challenge 2019),
  covering **1,595,923** events across **251,734** cases
- Discovered that a single process model cannot describe this process —
  at least **four** segmented models are required by item category, since
  the two dominant flow types ("3-way match, invoice before GR", **77.37%** of events and "3-way match, invoice after GR", **20.00%** of events) produce unreadable
  "spaghetti" models even after excluding known sub-populations
- Found median end-to-end invoice clearing takes **63** days, driven
  primarily by the Invoice Receipt → Clear Invoice stage (accounting for
  roughly two-thirds of the median total), with throughput varying mainly by category, activity and vendors (e.g. throughput time between the fastest and slowest vendors varies **20x**, requiring a targeted process improvement analysis)
- Trained and tuned **three predictive models**: Case-level throughput
  prediction (Part 1, champion: tuned XGBoost, RMSE = **20.05** days, R² = **0.574**)
  and vendor reliability classification (No Award / Bronze /
  Silver+) for existing and new vendors (Part 2, Models A and B; Model
  B's champion: Random Forest, macro F1 = **0.73** in cross-validation and **0.50** on the test set)
- Model verification with SHAP & dtreeviz: Feature importance of each champion model (Part 1: tuned XGBoost, Part 2, Model B: Random Forest) is consistent across three explainability methods — for example, `spend_classification_NPR` and `order_value` account for **58%** of Model B's total feature importance
- Social network analysis: Human users dominate the process (**589** human users execute **65.6%** of events), while just **19** batch accounts appear in **32.6%** of cases but hand **95.7%** of their work back to humans; the waiting time before clearing depends on who records the invoice (**21.95** to **43.95** days, **51.09** for batch accounts)
- Object-centric process mining: **79.20%** of items have exactly one goods receipt and one invoice, only **8,044** have three or more objects (without service entry sheets); surplus invoices, not more objects in general, go with longer clearing (median **55.04** vs. **31.11** days for surplus goods receipts), and the vendor explains **39.28%** of the invoice lag after goods receipt
- Power BI reports reproduce the notebook results and provide a static monitoring prototype of the analyzed process: Only **37.4%** of invoices are paid within 30 days and **66.9%** of items follow the documented process (**85.2%** of completed items)
- Business recommendations: (1) Applying the tuned XGBoost throughput model
  (Part 1) to open cases identifies poor-performing vendor groups
  demanding closer attention (e.g. "Insufficient Data" vendors, **~106** days
  to clear on average); applying Model B's champion Random Forest to
  vendor-tier prediction demonstrates confident, correct predictions
  (**>99%** top probability) in clear-cut cases, while also revealing when a
  prediction is a genuine close call that should be manually verified
  rather than used for automatic classification; (2) a PICK chart ranks **nine**
  process improvement actions, **four** of which promise high payoff at low
  difficulty: Review the largest slow-paying vendors, an early warning for
  open items, analysis of the slowest sub-spend areas and clearing or closing
  uncleared invoices
- Business impact: Since over **60%** of total procurement value results from
  operational efforts, according to [Bain & Company (2022)](https://www.bain.com/insights/how-to-succeed-in-procurement-in-2022/), combining process mining and machine learning helps to identify real
  operational deficiencies — e.g. complex process flows, poor vendor
  performance — and predict them early, enabling active management decisions to improve overall procurement outcomes

## Project Overview

This project applies process mining and predictive modeling to a real-world SAP procurement event log provided by [BPI Challenge 2019](https://icpmconference.org/2019/icpm-2019/contests-challenges/bpi-challenge-2019/), covering the full pipeline from process discovery to predictive models and a Power BI monitoring prototype. The analysis follows the three classical process mining stages — **process discovery**, **conformance checking** and **process enhancement** — extends enhancement into **predictive process monitoring** using machine learning and adds the **resource** and **object-centric** perspectives as extensions.

**Key steps:**
1. Load and clean the BPI 2019 event log (Notebook 1)
2. Process discovery — discover the as-is process with PM4Py (Notebook 2)
3. Conformance checking — identify deviations from the ideal process flow (Notebook 3)
4. Process enhancement — bottleneck and delay analysis using timestamp data (Notebook 4)
5. Feature engineering for delay and vendor-reliability prediction (Notebook 5)
6. Train and tune three predictive models — case-level throughput prediction (Part 1) and vendor Award tier prediction for existing and new vendors (Part 2, Models A & B) (Notebook 6)
7. Explain model predictions with SHAP and dtreeviz (Notebook 7)
8. Social network analysis — handover networks, human vs. automated resources and workload effects (Notebook 8)
9. Object-centric process mining — goods receipt and invoice objects in OCEL 2.0, cross-checked with OCPQ (Notebook 9)
10. Power BI reporting — prepare the data model (Notebook 10) and build the main report and process map in Power BI Desktop

## Business Problem

The dataset originates from the [BPI Challenge 2019](https://icpmconference.org/2019/icpm-2019/contests-challenges/bpi-challenge-2019/): 
a large multinational company headquartered in the Netherlands, operating in the coatings and paints industry across 60 subsidiaries, submitted its purchase order handling process for investigation. The process owner's motivation was **compliance** — understanding not just how the process runs, but also where and how severely it deviates from expectation.

This project follows the three original questions posed by the BPI Challenge, extended with a predictive layer and two analytical extensions:

1. **Process discovery:** Is there a collection of process models that together properly describe the process captured in this data? (The challenge itself identifies at least four underlying flow types — 3-way matching with GR-based invoicing, 3-way matching without, 2-way matching and consignment.)
2. **Throughput analysis (enhancement):** What is the throughput of the invoicing process — the time between goods receipt, invoice receipt and payment (invoice clearing) — including matching the correct goods receipts to invoices when a single line item has several of each?
3. **Conformance and deviation:** Which purchase documents stand out from the log, where do they deviate from the discovered process models and how severe are these deviations — both in terms of process flow and invoice values (e.g. vendors producing disproportionate rework due to invoice errors)?
4. **Prediction (beyond the original challenge questions):** Based on the findings in sections 1-3, three predictive models were developed addressing throughput and vendors' performance:
   - Part 1 — Case-Level Throughput Prediction: How long will a specific case take to clear?
   - Part 2 — Vendor Award Prediction: How reliable is an existing vendor (Model A; vendor-level) or a new vendor (Model B; order-level)? 
5. **Resource and object perspectives (this project's extensions):** Who hands work to whom and does the recorder affect delays (social network analysis)? How do multiple goods receipts and invoices per item relate to delays and how long does an invoice wait for its goods receipt at object level (object-centric process mining, which also addresses the matching problem in question 2)? The results are brought together in two Power BI reports and prioritized in a PICK chart of recommended actions.

## Dataset

- **Source:** BPI Challenge 2019 — SAP procurement event log, published via [4TU.ResearchData](https://data.4tu.nl/articles/_/12715853/1) ([direct file download](https://data.4tu.nl/file/35ed7122-966a-484e-a0e1-749b64e3366d/864493d1-3a58-47f6-ad6f-27f95f995828), 
  `BPI_Challenge_2019.xes`, ~695 MB uncompressed)
- **License:** CC BY 4.0 (dataset) — separate from this repository's MIT license, which covers code only. Citation: van Dongen, B.F., *BPI Challenge 2019*. 4TU.ResearchData.
- **Format:** IEEE XES standard, read natively via `pm4py.read_xes()`
- **Scope:** 1,595,923 events across 251,734 cases (case ID = purchase
  document + item), spanning 76,349 purchase documents, 42 activities and
  627 users (607 human, 20 batch/automated) — covering purchase orders
  submitted primarily between January 2018 and January 2019, across 60
  subsidiaries
- **Key attributes:** Case ID, activity, timestamp, resource (user), purchasing document ID, item type, item category (3-way with/without GR-based invoicing, 2-way, consignment), vendor, company (subsidiary), spend classification text, GR-based invoice verification flag, goods receipt flag
- **Note:** The raw `.xes` file is not committed to this repository due to its size — see the link above to download it directly. `data/raw/` is excluded via `.gitignore`.

## Approach

The project follows the process mining cycle of discovery, conformance and enhancement ([van der Aalst, 2022](https://link.springer.com/chapter/10.1007/978-3-031-08848-3_1); [van Eck et al., 2015](https://leemans.ch/publications/papers/caise2015eck.pdf)). The two Power BI reports (`invoice_to_payment_report` and `invoice_to_payment_process_map`) add a monitoring prototype: the [Process Mining Manifesto](https://link.springer.com/chapter/10.1007/978-3-642-28108-2_19) describes operational support as detecting, predicting and recommending; the reports detect deviations and bottlenecks and show the predictions, and the README derives recommendations from them. As the reports are based on a static snapshot instead of running cases, they show what such monitoring could look like rather than providing it.

| Stage | Notebooks | Power BI reports |
|---|---|---|
| Data preparation | 01 Data loading & cleaning, 10 Power BI data preparation | – |
| Discovery | 02 Process discovery, 08 Social network analysis, 09 Object-centric process mining | Main report: 2 Process Explorer; process map: Top Variants |
| Conformance | 03 Conformance checking | Main report: 3 Deviations & Bottlenecks; process map: Conformance by Variant |
| Enhancement | 04 Process enhancement, 05 Feature engineering, 06 Throughput and vendor prediction, 07 Explainability | Main report: 4 Vendors & Spend, 5 Prediction Models |
| Monitoring | – | Main report: 1 Overview (prototype) |

- **Process Mining:** PM4Py for process discovery (Inductive Miner) and
  conformance checking against the expected purchase-to-pay flow
- **Segmented analysis:** Where relevant, process discovery, conformance
  checking and duration analysis are performed both in aggregate and
  segmented by item category (the four flow types), vendor and activity
  — since aggregate metrics can mask meaningful variation across these
  dimensions (e.g. a vendor-wide average duration can look acceptable
  while masking poor performance concentrated in a few individual
  vendors)
- **Conformance checking:** BPI 2019 lacks a formal, machine-readable
  reference (de jure) process model, a known gap also faced by both
  winning BPI Challenge 2019 submissions
  ([Augusto, Leno & Reissner, 2019](https://icpmconference.org/2019/wp-content/uploads/sites/6/2019/07/BPI-Challenge-Student-Submission-1.pdf);
  [Diba, Remy & Pufahl, 2019](https://icpmconference.org/2019/wp-content/uploads/sites/6/2019/07/BPI-Challenge-Submission-6.pdf)) —
  this project checks conformance against two baselines instead: (1) a de
  facto model discovered from the log's dominant behavior and (2) a
  lightweight de jure reference following the challenge's documented flow
  (Purchase Order → Goods Receipt → Invoice Receipt → Clear Invoice)
- **Feature Engineering:** Three feature tables built for two predictive
  analyses (Notebook 5):
  - Part 1: target `gr_to_clear_days` (Goods Receipt → Clear Invoice in
    days, continuous), similar to
    [Rząd et al. (2019)](https://icpmconference.org/2019/wp-content/uploads/sites/6/2019/07/BPI-Challenge-Submission-2.pdf);
    prediction point restricted to information known as-of-Goods-Receipt
  - Part 2: target No Award / Bronze / Silver+ (3-class), based on
    `ir_to_clear_days` (Invoice Receipt → Clear Invoice in days); tiers
    are adapted from the UK's
    [Fair Payment Code](https://www.smallbusinesscommissioner.gov.uk/fpc/code-criteria/),
    with the Silver tier's small-business sub-criterion replaced by a
    stricter 90%-within-30-days threshold and Silver merged with Gold
    into Silver+ to resolve a small-sample problem
- **Machine Learning:** Two predictive analyses (Notebook 6) — Part 1:
  case-level throughput prediction (champion model: XGBoost,
  Optuna-tuned, tracked in W&B), cross-validated against
  [Rząd et al. (2019)](https://icpmconference.org/2019/wp-content/uploads/sites/6/2019/07/BPI-Challenge-Submission-2.pdf);
  and Part 2: vendor Award tier prediction, using separate models for
  existing vendors (Logistic Regression, Decision Tree, both logged on
  W&B) and new/thin-history vendors (champion model: Optuna-tuned Random
  Forest, logged on W&B)
- **Explainability:** SHAP for global and individual-case feature
  importance, complemented by a dtreeviz visualization of a
  representative decision tree for structural interpretability, applied
  to both champion models

## Extensions

Three extensions complete the core analysis:

- **Social network analysis (Notebook 8):** The resource perspective of the
  process on the SRM-excluded log, along three questions: who hands work to
  whom and which resources sit at the center of the process (handover and
  centrality analysis with PM4Py); whether steps run by automated (batch)
  accounts differ from human steps in throughput, deviation rate and
  exception patterns, motivated by agent behavior mining
  ([Vu et al., 2026](https://arxiv.org/abs/2606.20669)); and whether a
  heavier workload changes how fast a resource works, testing the inverted U
  of the Yerkes-Dodson law
  ([Nakatumba & van der Aalst, 2010](https://www.vdaalst.com/publications/p585.pdf))
- **Object-centric process mining (Notebook 9):** An OCEL 2.0 log that links
  each event to all business objects it touches (purchase order items, goods
  receipts, invoices and more) instead of flattening them into one case, to
  answer three research questions: whether more related objects go with
  longer delays (RQ1), how long invoices and goods receipts wait for each
  other at object level (RQ2), and whether vendors can be segmented by their
  object-interaction pattern (RQ3); all results are computed with PM4Py and
  pandas and cross-checked with [OCPQ](https://ocpq.aarkue.eu/)
- **Power BI reports (Notebook 10):** A star-schema data model of twelve
  tables, a five-page main report (Overview, Process Explorer, Deviations &
  Bottlenecks, Vendors & Spend, Prediction Models) and a separate process
  map report built with the
  [From Visuals Process Chart](https://fromvisuals.com/docs/process-chart/);
  see [`powerbi/`](powerbi/) for the report files, PDF exports and setup

## Key Findings — Core Analysis

*For the complete analysis, methodology and supporting data tables, see
the relevant notebook — section references are noted throughout below.*

**1. Process discovery:** Segmenting by `case:Item Category` reveals the
root cause of BPI 2019's known complexity — the two dominant flow types,
**Process 1 ("3-way match, invoice before GR", 77.37% of events)** and
**Process 2 ("3-way match, invoice after GR", 20.00% of events)**, together
account for 97.4% of all activity yet produce unreadable "spaghetti"
models even after excluding known sub-populations like SRM cases, while
the two smaller categories are clean and interpretable. This confirms the
challenge's own suggestion that item properties should determine which of
(at least) four required models applies (Notebook 2).

![3-way match, invoice before GR](images/02_process_discovery/petri_net_3way_before_gr.png)

*Figure 1: The dominant flow type (77% of events) produces an unreadable
"spaghetti" model — visual confirmation that a single unsegmented model
cannot describe this process.*

**2. Throughput analysis (enhancement):** The median throughput across each stage of the invoicing process is:

- **GR → Invoice Receipt:** 9.14 days (n = 210,370)
- **Invoice Receipt → Clear Invoice:** 42.05 days (n = 183,293)
- **GR → Clear Invoice (end-to-end):** 63.00 days (n = 182,808)

The **main driver** of end-to-end throughput is the Invoice Receipt →
Clear Invoice stage, accounting for roughly two-thirds of the median
total.

*Note on methodology:* throughput is calculated using simplified
first-occurrence matching — the first Goods Receipt event is matched to
the first Invoice Receipt event and so on. The challenge's deeper
question — precisely matching *multiple* GR and invoice messages within a
single line item, where several of each can occur — is deferred to the
planned Object-Centric Process Mining (OCPM) extension.

This 63-day aggregate figure masks substantial heterogeneity:

- **By category:** Segmenting the three throughput deltas (GR→IR,
  IR→Clear, GR→Clear) by `case:Item Category` shows the two dominant flow
  types — **"3-way match, invoice before GR"** (77.4% of events) and
  **"3-way match, invoice after GR"** (20.0% of events) — converge on a
  similar **~63-day** end-to-end total, but via opposite internal patterns.
  "Invoice after GR" is *front-loaded* — most of its delay happens early,
  in the GR→IR stage (26 days) — while "invoice before GR" is
  *back-loaded*, with GR→IR taking only 9 days but IR→Clear stretching to
  43 days. Two categories can share the same headline number while having
  entirely different underlying bottlenecks.
- **By vendor:** Throughput varies over **20x** between the fastest and
  slowest vendors and *where* the delay occurs also differs by vendor —
  e.g. `vendor_0135` is the single *fastest* vendor at the GR→IR stage
  (2 days) but the *slowest* overall (111 days end-to-end), since its
  entire delay concentrates in the later IR→Clear stage. A vendor that
  looks fast at one checkpoint can still be the worst performer overall.
- **By activity:** Excluding SRM cases, five recurring patterns emerged
  among the top 20 transitions by occurrence and the longest-duration
  transitions among pairs occurring at least 50 times (186 of 383 pairs).
  The core process flow confirms "Record Invoice Receipt" → "Clear
  Invoice" (133,595 occurrences, median **36.19 days**) as the single **primary
  bottleneck** — direct, activity-level confirmation that IR→Clear is the
  main driver of end-to-end throughput.

![Activity-Level Bottleneck Analysis by Theme](images/04_process_enhancement/activity_bottleneck_by_theme.png)

*Figure 2: Five recurring patterns emerge across the process's top
transitions — approval-related delays, the core process flow, a
deviation cluster, a payment-block sub-flow and repetitive self-loop
activities — mapping directly onto where and why cases actually slow
down.*

**3. Conformance and deviation:** Conformance depends heavily on the reference model and level of
aggregation used — de facto, de jure, vendor and document views each
surface different, complementary insights (Notebook 3). Two of the three
findings below compare directly against the de jure model shown here;
document-level deviation is assessed against the de facto model instead.

![De jure model](images/03_conformance_checking/de_jure_model.png)

*Figure 3: The de jure model — the documented core sequence — fits only
67% of cases exactly, confirming that each flow type requires its own
reference model.*

- **Which purchase documents stand out?** Several documents show 97-100%
  of their line items deviating (e.g. `4507021416`: 172/172 items, 100%).
  Documents follow an even more extreme long tail than vendors (max: 429
  items), yet only 1 of the top 10 deviating documents also appears among
  the top 10 largest overall — confirming document-specific factors, not
  size, drive these deviations.
- **Where are deviations and how severe?** An unfiltered de facto model
  shows 99.6% fitness, while the documented de jure policy shows only **67%**
  — each flow type genuinely needs its own reference model.
  Cross-referencing deviator groups against de jure rules reveals **two
  striking, counterintuitive patterns**: violations are nearly **5x** higher
  among general deviators versus baseline at the final invoice-clearing
  step — suggesting this is where genuine process friction happens
  (disputes, manual intervention, blocked payments) — while
  high-multiplicity deviators are the **most** compliant group on every
  single rule, well below baseline — indicating these cases deviate due
  to structural complexity (multiple GR/invoice objects per case), not
  genuine non-compliance. A single-case-notion model cannot represent
  this distinction cleanly, directly motivating the planned OCPM
  extension.

  | Model / Group | PO Item → GR | GR → Invoice Receipt | Invoice Receipt → Clear Invoice |
  |---|---|---|---|
  | Baseline (all cases) | 6.58% | 10.94% | 13.16% |
  | All de facto deviators (8,486) | 5.89% | 19.60% | 64.00% |
  | High-multiplicity deviators (2,349) | 1.45% | 6.48% | 7.58% |

- **Which vendors produce disproportionate rework?** Among the top 100
  vendors by volume, 26 unique vendors appear across the three "worst 10"
  lists, with violation rates (**24-38%**) substantially above baseline. For instance,
  `vendorID_0282` shows a genuine 100% violation rate on invoice clearing
  (277/277 cases). Notably, the two highest-volume vendors overall
  (`vendorID_0136`, `vendorID_0120`, 13,000+ cases each) show only
  moderate violation rates (2.97-23.23% and 1.79-20.54%) — indicating
  **business volume does not drive violations; the worst rates
  concentrate among mid-sized vendors.**

**4. Prediction (beyond the original challenge questions, Notebook 6):** Based on these findings, three models were developed predicting throughput
(Part 1) and vendors' performance (Part 2):

- **Part 1 — Case-Level Throughput Prediction:** The **champion model
  tuned XGBoost** achieves **RMSE 20.05 days** (R² 0.574) on the test set,
  outperforming Linear Regression, Decision Tree and Random Forest
  baselines and cross-validated against
  [Rząd et al. (2019)](https://icpmconference.org/2019/wp-content/uploads/sites/6/2019/07/BPI-Challenge-Submission-2.pdf).
  A prior study's top-cited predictor was found to rely on information
  not actually knowable at this project's stricter, genuinely
  forward-looking prediction point. Feature importance is dominated by a
  single spend category (`sub_spend_area_Labels`, importance **0.154**) — cases in this
  category take a consistent **33.5-day-longer** median throughput than all
  others, a concrete, actionable pattern. Performance also varies
  meaningfully by vendor reliability tier, with Gold-tier vendors' cases
  predicted most accurately and Silver-tier the least.

- **Part 2 — Vendor Award Prediction:** Two complementary models predict
  a vendor's reliability tier (No Award/Bronze/Silver+) — **Model A** for
  existing vendors (Logistic Regression: macro F1 0.455, Decision Tree:
  macro F1 0.416, constrained by only 445 rated vendors, no single
  champion given their distinct error profiles) and **Model B** for
  new/thin-history vendors (macro F1 0.50 on a held-out test set,
  cross-validated **macro F1 0.729**, trained on 166,447 transactions). A
  significant methodological finding — `XGBClassifier` silently ignoring
  `class_weight` — was caught and corrected during development, revealing
  **Random Forest** as the **champion model**. Given each model's real
  limitations, predictions are intended to **support — not replace — manual
  review**, especially for close calls between adjacent tiers.

![Model B confusion matrix](images/06_throughput_and_vendor_prediction/model_b_confusion_matrix.png)

*Figure 4: Model B's confusion matrix shows that errors concentrate almost
entirely between adjacent tiers — a coherent, ordered sense of vendor
reliability, even where exact boundaries remain uncertain.*

**SHAP & dtreeviz Explainability (Notebook 7):** Three independent
methods (built-in feature importance, SHAP and tree structure)
consistently agree on each model's dominant drivers — `vendor_tier_No
Award` and `sub_spend_area_Labels` for Part 1; `spend_classification_NPR`
and `order_value` for Model B — providing strong evidence that these
patterns reflect genuine structure in the data, not artifacts of any
single measurement approach.

![dtreeviz structural visualization (Part 1)](images/07_shap_dtreeviz_explainability/part1_dtreeviz.png)

*Figure 5: A representative tree from the XGBoost ensemble (Part 1) shows
its very first split is on `vendor_tier_No Award` — the model's single
most important decision — directly confirming the same feature identified
as dominant by two independent methods.*

![Model B SHAP summary](images/07_shap_dtreeviz_explainability/model_b_shap_summary.png)

*Figure 6: Model B's SHAP summary independently confirms
`spend_classification_NPR` and `order_value` as the dominant drivers of
vendor tier predictions, consistently across all three award tiers.*

## Key Findings — Extensions

**Social network analysis (Notebook 8):**
- **589** human users execute **65.6%** of events; the **19** batch accounts perform only **12** activities but appear in **32.6%** of cases, and **95.7%** of their handovers go to a human (human → batch → human)
- Centrality reveals four roles: work sinks at the end of the process (e.g. `user_002`, `user_005`), brokers between process phases (e.g. `user_029`), a source starting cases (e.g. `user_045`) and a hub at invoice entry (e.g. `user_013`)
- The bottleneck Record Invoice Receipt → Clear Invoice is not caused by clearing (`user_002` clears **86.9%** of it at the overall median); the waiting time varies with who records the invoice (**21.95** to **43.95** days, **51.09** for batch accounts)
- Workload does not follow the inverted U of the Yerkes-Dodson law: at invoice entry, recorders are faster in busier weeks (**9.1%** shorter lag per standard deviation)

![Handover-of-work network](images/08_social_network_analysis/handover_network.png)

*Figure 7: The handover-of-work network shows the four resource roles: work
sinks at the end of the process (`user_002`, `user_005`), brokers between
process phases (`user_029`, `user_071`), a source starting cases
(`user_045`) and a hub at invoice entry (`user_013`); batch accounts (orange)
sit between human steps rather than forming chains.*

**Object-centric process mining (Notebook 9):**
- Object multiplicity is rare: **79.20%** of items have exactly one goods receipt and one invoice; more related objects do not go with longer payment delay (Spearman **−0.009**), but surplus invoices do (median clearing time **55.04** vs. **31.11** days for surplus goods receipts)
- The object-centric directly-follows graph separates the invoice and goods receipt flows: invoices mostly run Vendor creates invoice → Record Invoice Receipt → Clear Invoice, a second path leads via Remove Payment Block (**54,359** invoice receipts, **46,944** of them then cleared), and **29,516** invoices end at the receipt without clearing; goods receipts have a single step (**2,001** cancellations)
- The invoice follows its goods receipt after a median of **9.21** days; the **vendor** explains **39.28%** of this lag and **63.65%** of the clearing-time variation, the recorder adds **8.33%** beyond it, which answers the open question from Notebook 8
- k-means separates one large mainly one-to-one vendor cluster (**443** vendors) from three small segments (high multiplicity, invoice surplus, service); OCPQ reproduces four key figures exactly

![Object-centric directly-follows graph](images/09_object_centric_process_mining/ocdfg.png)

*Figure 8: The object-centric directly-follows graph separates the invoice
flow (top) from the goods receipt flow (bottom); invoices take either the
direct path to clearing or a second path via payment block removal, while
goods receipts have a single step.*

**Power BI reports (Notebook 10, [main report PDF](powerbi/invoice_to_payment_report.pdf), [process map PDF](powerbi/invoice_to_payment_process_map.pdf)):**
- The reports reproduce the notebook results exactly (e.g. rule violations **13.16%**, bottleneck median **36.19** days, Notebook 9 segment medians) and bring them together on five pages plus a process map
- Only **37.4%** of invoices are paid within 30 days and **67.3%** within 60 days, far below the Fair Payment Code's 95% target; invoice receipt → clearing causes **35.3%** of all waiting time between activities
- **1,373** of **7,711** variants cover the **66.9%** of main-flow items that follow the documented process; on completed items only, the de jure fit rises to **85.2%**, so many apparent deviations are items still open at extraction

![Power BI report, Overview page](images/powerbi/01_overview.png)

*Figure 9: The Overview page of the Power BI report monitors payment
performance against the Fair Payment Code: only 37.4% of invoices are paid
within 30 days and 67.3% within 60 days, far below the 95% target.*

## Business Recommendations

The recommendations cover two areas: how to use the prediction models in practice and which process improvements to prioritize. The findings of the prediction models and of the overall process mining analysis (summarized in the Power BI report) are combined in an impact/effort matrix to prioritize actions, following the impact/effort matrix of the [American Society for Quality](https://asq.org/quality-resources/impact-effort-matrix) and the PICK chart for process improvement decisions ([Badiru & Thomas, 2013](https://www.afit.edu/BIOS/publications/BadiruandThomas,PICKChartQuantification,2013.pdf)). Each recommendation is rated by its expected **payoff** and the **difficulty** of implementing it; both ratings are estimates, with the payoff based on the evidence from the notebooks and the Power BI report (page numbers refer to the report). The PICK chart sorts the recommendations into four quadrants: **Possible** (easy, low payoff), **Implement** (easy, high payoff), **Challenge** (hard, high payoff) and **Kill** (hard, low payoff). The data shows where time is lost, not why. In a real project, the recommendations would be starting points to investigate and validate with the process owners, who were not available for this public dataset.

### Using the prediction models

- **Part 1, throughput monitoring:** Applied to the **38,047** open cases, the champion model predicts average clearing times from **~32 days** (Gold-tier vendors) to **~106 days** (vendors with insufficient data). "No Award" vendors hold **68%** of the open cases, so even moderate delays add up; Gold-tier vendors are fast enough to support early-payment discounts where such terms exist.
- **Part 2, new-vendor tiers:** Model B returns a probability per tier, not just a label. Predictions with a clear top probability (**> 80–90%**) can be treated as reliable; close calls between adjacent tiers (within **~15** percentage points) need a manual look.

  | Case | Item Category | Order Value | Bronze | No Award | Silver+ | Predicted | Actual |
  |---|---|---|---|---|---|---|---|
  | A | Sales | €2 | 0.1% | 0.0% | **99.9%** | Silver+ | Silver+ ✓ |
  | B | Packaging | €18,984 | 0.0% | **100.0%** | 0.0% | No Award | No Award ✓ |
  | C | Sales | €31 | **53.6%** | 8.2% | 38.2% | Bronze | Silver+ ✗ |

  Cases A and B are confident, correct predictions; Case C shows the model's main limitation: a Silver+ vendor predicted as Bronze, with the top two probabilities only ~15 points apart.

Neither model is strong enough on its own. **Model A** (existing vendors, 445 rated vendors) stays limited (macro F1 **0.455** / **0.416**) and is not recommended for standalone use. The champions, **tuned XGBoost** (RMSE **20** days) and **Random Forest** for Model B (macro F1 **0.73** in cross-validation, **0.50** on the test set), can **support, not replace, manual review**. Overall, they can serve as an early-warning and monitoring tool to flag which open cases and which vendors need a closer look.

### PICK Chart

| Payoff ↓ / Difficulty → | **Easy** | **Hard** |
|---|---|---|
| **High** | **Implement:**<br>A1 Review slow large vendors<br>A2 Early warning for open items<br>A3 Analyze slow sub-spend areas<br>A4 Handling of uncleared invoices | **Challenge:**<br>A5 Faster clearing after invoice receipt<br>A6 Quicker payment block removal<br>A7 Earlier invoice capture after goods receipt |
| **Low** | **Possible:**<br>A8 Review of quick cancellations | **Kill:**<br>A9 Separate validation process for multiple goods receipts and invoices |

#### Action table

| # | Action | Evidence | Payoff (estimate) | Difficulty (estimate) |
|---|---|---|---|---|
| A1 | Review payment terms and clearing with the largest slow-paying vendors | `vendorID_0104` (€32.1M net worth) pays **1.0%** within 30 days, `vendorID_0136` **2.5%** (clearing **105.9** days); the top 10 vendors hold **23.1%** of net worth (page 4) | High | Easy |
| A2 | Implement an early warning for open items: model prediction for typical items, a simple rule for long-running ones (e.g. open > 60 days after goods receipt) | The clearing-time model is most precise for typical durations (RMSE **12.83** days for 61–90 days) and least for long ones (**30.27** days for > 90 days, page 5) | High | Easy |
| A3 | Analyze the slowest sub-spend areas first | Sub-spend area is the strongest driver of clearing time (**52.3%** of XGBoost feature importance, page 5) | High | Easy |
| A4 | Clear or close invoices that are not followed by clearing | **13.2%** of invoices in the main flow are not followed by clearing, up to **23.2%** for `vendorID_0136` (page 3); part of them are items still open at extraction | High | Easy |
| A5 | Speed up clearing after invoice receipt (payment-run frequency, approval workflow) | Invoice receipt → clearing causes **35.3%** of all waiting time (median **37.3** days); only **37.4%** of invoices are paid within 30 days vs. the 95% Fair Payment Code target (pages 1 and 3) | High | Hard |
| A6 | Shorten payment-block handling | Remove Payment Block → Clear Invoice causes **11.0%** of all waiting time (median **27.7** days, page 3) | High | Hard |
| A7 | Faster invoice capture after goods receipt (e.g. e-invoicing) | Goods receipt → invoice receipt causes **13.9%** of all waiting time (median **12.2** days, page 3) | High | Hard |
| A8 | Review purchase order items that are deleted shortly after creation | **4,808** items go straight from Create Purchase Order Item to Delete Purchase Order Item, after a median of **0.9** days (process map, conformance page) | Low | Easy |
| A9 | Separate validation for items with several goods receipts or invoices | **0%** of these items follow the documented process, but they are only about **3%** of the main flow (page 3) | Low | Hard |

*The nine actions are examples derived from the analysis, not an exhaustive list.*

## Limitations & Further Research

- **Data and scope:** The event log is a snapshot of purchase orders from 2018; items still open at extraction appear incomplete (most start months after August 2018 have few cleared items). `companyID_0000` accounts for over 99.6% of cases, leaving the remaining subsidiaries too small for a meaningful comparison and the dataset is almost entirely concentrated in a single 13-month window (Jan 2018–Jan 2019), leaving too little genuine variation for a time-based analysis (Notebooks 1, 2 and 4).

- **Process mining:** The de jure model covers only the four core activities of the main flow (Create Purchase Order Item → Record Goods Receipt → Record Invoice Receipt → Clear Invoice) and token-based replay ignores all other activities. Items still open at extraction count as deviations: on completed (cleared) items only, the de jure fit rises from **66.9%** to **85.2%** (172,979 items). No process owners were available to validate the documented process, the findings or the effort estimates in the action table.

- **Methodological trade-offs (prediction):** A strict as-of-GR prediction point (Part 1) excludes some potentially predictive signals to avoid hindsight leakage; vendor-grouped splitting prevents data leakage at the cost of fine-grained class-balance control; merging Silver and Gold into Silver+ resolved a small-sample problem for Model A, though Model B's larger scale might support keeping them separate.

- **Known limitations (prediction):** Silver+ remains difficult to predict across every model tested, likely a genuine data limitation rather than a fixable modeling gap. Model B reaches a macro F1 of **0.73** in cross-validation but **0.50** on the test set; the cause of this gap has not yet been analyzed. Model B's predictions rest heavily on just two features (`spend_classification_NPR` and `order_value`, 58% combined importance), so its robustness depends on those two fields' ongoing data quality. Only four mainstream models were tested per part; LightGBM/CatBoost were considered but not included given time constraints.

- **Reporting:** The Power BI report is a monitoring prototype on a static snapshot; live monitoring would need a regular data refresh and alerts in Power BI Service. The process map uses the [From Visuals Process Chart](https://fromvisuals.com/docs/process-chart/), which is free for personal use in Power BI Desktop but requires a license per user in published reports.

- **Further research:** A richer documented process model and conformance checking on completed cases only; an analysis of the cross-validation vs. test gap of Model B; a staged extension predicting from Invoice Receipt onward (once `gr_to_ir_days` is known) to improve on Part 1's current as-of-GR model; keeping Gold/Silver separate for Model B specifically; testing LightGBM/CatBoost for a fuller comparison; investigating whether the `sub_spend_area = Labels` throughput gap reflects a genuine process bottleneck or a data artifact; a comparison with published BPI Challenge 2019 submissions.

*See Notebook 6, Section 6.6 for the full discussion of the prediction points.*

## Tools & Technologies

PM4Py · OCPQ · pandas · NetworkX · statsmodels · scikit-learn · XGBoost · Optuna · Weights & Biases · SHAP · dtreeviz · joblib · Power BI (DAX, Power Query M, PBIP/TMDL) · [From Visuals Process Chart](https://fromvisuals.com/docs/process-chart/)

## Repository Structure

```
invoice-to-payment-process-optimization/
│
├── README.md
├── LICENSE
├── requirements.txt
├── .gitignore
│
├── notebooks/
│   ├── 01_data_loading_cleaning.ipynb
│   ├── 02_process_discovery.ipynb
│   ├── 03_conformance_checking.ipynb
│   ├── 04_process_enhancement.ipynb
│   ├── 05_feature_engineering.ipynb
│   ├── 06_throughput_and_vendor_prediction.ipynb
│   ├── 07_shap_dtreeviz_explainability.ipynb
│   ├── 08_social_network_analysis.ipynb
│   ├── 09_object_centric_process_mining.ipynb
│   └── 10_powerbi_data_prep.ipynb
│
├── powerbi/
│   ├── invoice_to_payment_report.pbip              (Power BI project)
│   ├── invoice_to_payment_report.SemanticModel/    (TMDL: tables, measures, relationships)
│   ├── invoice_to_payment_report.Report/           (report pages and visuals)
│   ├── invoice_to_payment_report.pdf               (static export, five pages)
│   └── invoice_to_payment_process_map.pdf          (static export of the process map report)
│
└── images/
    ├── 02_process_discovery/
    ├── 03_conformance_checking/
    ├── 04_process_enhancement/
    ├── 06_throughput_and_vendor_prediction/
    ├── 07_shap_dtreeviz_explainability/
    ├── 08_social_network_analysis/
    ├── 09_object_centric_process_mining/
    └── powerbi/                                    (screenshots of all report pages)
```

## Acknowledgements

- Dataset provided by [BPI Challenge 2019](https://icpmconference.org/2019/icpm-2019/contests-challenges/bpi-challenge-2019/) as the 9th International Business Process Intelligence Challenge (see the [Dataset](#dataset) section for details)
- This project was completed as a self-guided capstone following the [Process Mining: Data Science in Action](https://www.coursera.org/account/accomplishments/verify/XHZJ9LTUM18L) certificate 🎓 (TU Eindhoven via Coursera)
- AI assistance provided by Claude (Anthropic) for code guidance, interpretation refinement and documentation support

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

*Note on the dataset:* The MIT License applies to the code in this repository only. The BPI Challenge 2019 dataset is licensed separately under CC BY 4.0 via [4TU.ResearchData](https://data.4tu.nl/articles/_/12715853/1).

## Author

Johannes Kuhaupt, LL.M., PMP
[LinkedIn](https://www.linkedin.com/in/johanneskuhaupt/) · [GitHub](https://github.com/JohannesKuh/)
