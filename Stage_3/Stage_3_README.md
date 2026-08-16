# Stage 3 — Predictive Modelling: An Artificial Neural Network for Customer Churn Prediction

**Group 6 — Customer Churn Analysis**
Client: *Advanced Telecommunications Solutions (ATS)*
Work Integrated Learning · Jira project key **G6CAA**

---

## Project Overview

Stage 3 builds directly on the cleaned dataset and the customer segments produced in Stage 2. An
Artificial Neural Network (ANN) has been developed to predict customer churn from customer
attributes alone, its performance has been evaluated on a held-out test set, and its predictions
have been interpreted and then linked back to the Stage 2 customer segments.

The intention throughout this stage was not simply to produce a model that scores well, but to
produce one whose behaviour can be explained to a non-technical stakeholder at ATS. Every design
decision recorded below — the layer sizes, the dropout rates, the use of class weighting, and in
particular the exclusion of the `Cluster` label — was made with that explainability requirement in
mind. The findings, the churn and retention drivers, the targeted retention recommendations, and
the honest limitations of the work are documented in full in the Final Report.

---

## Important Note on Methodology — Target Leakage in the Stage 2 Clusters

During Stage 3 the team identified a methodological problem in the Stage 2 clustering work that
had to be addressed before any predictive model could be trusted.

Stage 2's K-Means clustering was performed on a feature set that included the (scaled) `Churn`
column itself. As a consequence, the resulting clusters strongly encode churn status rather than
discovering it — one cluster, for example, consists of 100% churned customers. Had the `Cluster`
label been passed into the ANN as an input feature, the network would effectively have been shown
the answer, and the reported accuracy would have been meaningless.

To avoid leaking the target variable into the Stage 3 model, the `Cluster` label is **excluded**
from the ANN's input features entirely. It is reintroduced only *afterwards*, as an independent
post-hoc check on the model's predictions (Section 9 of the notebook). The team considered it more
valuable to report a genuine, modest result than an inflated one, and this decision is documented
openly rather than quietly corrected.

Full detail is given in `Predictive_Modeling/Defined_Architecture_of_ANN_Model.docx` and in
`Final_Report/Final_Report.docx` (Section d).

---

## Project Objectives

- Reload and re-validate the Stage 2 cleaned, encoded and scaled feature set
- Define an ANN architecture (input, hidden and output layers) for binary churn classification
- Train the ANN with class weighting and regularisation (Dropout, EarlyStopping, ReduceLROnPlateau)
- Evaluate predictive performance (accuracy, precision, recall, F1, ROC-AUC, confusion matrix)
- Interpret the model through permutation feature importance and business-facing churn-rate breakdowns
- Cross-check the predictions against the Stage 2 customer segments
- Document the findings, recommendations and limitations in a Final Report
- Provide a script supporting the required video demonstration

---

## Dataset

```
Dataset/
└── Dataset_ATS_v2.csv
```

This is the same source file used in Stages 1 and 2: customer demographic, account and service
attributes, together with a `Churn` label (Yes / No). After the removal of 302 duplicate rows,
6,741 unique customer records remain, described by 9 customer attributes, with an overall churn
rate of approximately 26.6%.

---

## Repository Structure

```
Stage_3/
├── Dataset/
│   └── Dataset_ATS_v2.csv
│
├── clustering_analysis/
│   └── clustered_dataset.csv                     <- carried over from Stage 2; used only for the
│                                                    post-hoc segment-vs-churn comparison
│                                                    (Section 9 of the notebook), NOT as a model input
│
├── Predictive_Modeling/
│   ├── Defined_Architecture_of_ANN_Model.docx    <- Deliverable 3-1.1
│   ├── ANN_Churn_Prediction.ipynb                <- Deliverable 3-1.2 (training / evaluation code, executed)
│   ├── Dataset/
│   │   └── Dataset_ATS_v2.csv                    <- local copy so the notebook runs standalone
│   ├── Trained_Model/                            <- Deliverable 3-1.2 (trained model)
│   └── Results/                                  <- Deliverable 3-1.3 (evaluation artefacts:
│                                                    architecture diagram, training curves,
│                                                    confusion matrix, ROC curve, feature
│                                                    importance and churn breakdown charts,
│                                                    metrics.json, segment_churn_summary.csv)
│
├── Final_Report/
│   └── Final_Report.docx                         <- Sections a–d (findings, factors, recommendations,
│                                                    limitations) — Deliverable 3-2
│
├── Video_Demonstration/
│   └── Video_Demonstration_Script.docx           <- timed speaking script for the recording
│                                                    (see note below regarding the video file itself)
│
├── requirements.txt
└── README.md
```

---

## Model Summary

| | |
|---|---|
| **Architecture** | 9 (input) → Dense(32, ReLU) + Dropout(0.3) → Dense(16, ReLU) + Dropout(0.2) → Dense(8, ReLU) → Dense(1, Sigmoid) |
| **Loss / Optimiser** | Binary cross-entropy / Adam (lr = 0.001) |
| **Class imbalance** | Handled with computed class weights (~73 / 27 split) |
| **Regularisation** | Dropout, EarlyStopping, ReduceLROnPlateau |
| **Train / test split** | 5,392 / 1,349 customers (80/20, stratified) |
| **Accuracy** | 74.3% |
| **Precision (Churn)** | 51.1% |
| **Recall (Churn)** | 71.8% |
| **F1-score (Churn)** | 0.597 |
| **ROC-AUC** | 0.816 |
| **Top drivers** | `tenure`, `MonthlyCharges` (permutation importance) |

### How to read these numbers

The headline figure worth attention is not the accuracy but the recall of 71.8%: the model
correctly identifies roughly three out of every four customers who genuinely go on to churn. For a
retention use case this is the metric that matters, because the cost of missing an at-risk customer
is considerably higher than the cost of extending a retention offer to a customer who would have
stayed anyway. The corresponding precision of 51.1% reflects that deliberate trade-off, and the
ROC-AUC of 0.816 confirms that the model separates churners from non-churners far better than
chance across the full range of decision thresholds.

Full detail is given in `Predictive_Modeling/Defined_Architecture_of_ANN_Model.docx` and
`Final_Report/Final_Report.docx`.

---

## Key Findings

- **Tenure dominates.** Customers in their first twelve months churn at a substantially higher rate
  than long-standing customers, making the early relationship window the single highest-value
  intervention point for ATS.
- **Monthly charges are the second strongest driver.** Higher-billed customers are more likely to
  leave, and the combination of short tenure with a high monthly bill describes the highest-risk
  group in the dataset.
- **Contract type shows surprisingly little effect** in this particular dataset, which runs against
  the pattern usually reported in telecommunications churn literature. This is noted honestly in the
  Final Report rather than being explained away.
- **The Stage 2 segments align with the model's predictions** in the post-hoc comparison, which
  provides some reassurance that the two stages describe the same underlying customer behaviour —
  while remaining subject to the leakage caveat set out above.

---

## Note on the Video Demonstration

The required 10–15 minute video demonstration accompanies this stage. A fully timed speaking script
is provided at `Video_Demonstration/Video_Demonstration_Script.docx`, structured across eight
segments covering the introduction, the data recap, the rationale for excluding `Cluster`, the ANN
architecture, the training process, the evaluation results, the key findings, the recommendations,
and the limitations.

Please note that the video recording itself is not committed to this repository. Video files of this
length exceed the file size limit imposed by GitHub's web uploader, so the recording is submitted
through the unit's designated submission channel instead. This folder retains the script, which
documents the full content and structure of the demonstration.

---

## How to Reproduce

```bash
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace Predictive_Modeling/ANN_Churn_Prediction.ipynb
```

The notebook is committed in an executed state, so all plots and printed outputs are visible on
GitHub without needing to run anything. Re-executing it will reproduce the artefacts in
`Predictive_Modeling/Results/`. Minor variation in the final decimal place of the metrics is
expected between runs due to random weight initialisation, even though seeds are set.

---

## Team — Group 6

| Member | Role | Contribution to Stage 3 |
|---|---|---|
| Deepika Birwal | Project Manager | Planning, Jira administration, deliverable coordination |
| Ramandeep Kaur | Data Engineer | Data preprocessing, encoding and scaling pipeline |
| Sunidhi Chadha | Data Analyst | Clustering carried over from Stage 2, segment comparison |
| Anjana Hari | Data Analyst | ANN design, training, evaluation and interpretation |
| Gurnam Chopra | Business Analyst | Business framing, recommendations, limitations |

---

*Prepared by Group 6 for the Work Integrated Learning data analytics project (G6CAA).*
