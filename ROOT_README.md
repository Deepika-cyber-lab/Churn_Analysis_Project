# Customer Churn Analysis — Advanced Telecommunications Solutions

**Group 6 · Work Integrated Learning Data Analytics Project · Jira project key G6CAA**

---

## About This Project

Advanced Telecommunications Solutions (ATS) is losing customers at a rate that is materially
affecting revenue, and the business has limited visibility into which customers are at risk or why.
Group 6 was engaged to investigate that problem end to end: to clean and understand the customer
data, to identify meaningful customer segments, to build a predictive model capable of flagging
customers likely to churn, and finally to translate all of that into retention recommendations that
the business can actually act upon.

This repository holds the analytical work behind that engagement. It is organised by project stage,
so that the progression of the work — and the reasoning behind each decision, including the points
where the team revised its own earlier approach — can be followed from start to finish.

---

## Repository Structure

```
Churn_Analysis_Project/
├── Stage_2/          Data preparation and K-Means customer segmentation
├── Stage_3/          ANN churn prediction, evaluation, and the Final Report
└── README.md         This file
```

Each stage folder contains its own README describing that stage's objectives, structure, methods
and outputs in detail. Start there rather than here if you are looking for specifics.

---

## The Stages

### Stage 2 — Data Preparation and Customer Segmentation

Stage 2 established the analytical foundation for everything that followed. The raw ATS customer
dataset was cleaned, duplicate records were removed, categorical attributes were label-encoded, and
numeric attributes were scaled. K-Means clustering was then applied to group customers into
segments with broadly similar characteristics, and those segments were profiled and described in
business terms.

The cleaning and encoding pipeline built in this stage was carried forward unchanged into Stage 3,
which preserves continuity between the two pieces of analysis.

**Location:** [`Stage_2/`](Stage_2/)

### Stage 3 — Predictive Modelling with an Artificial Neural Network

Stage 3 moved from describing customers to predicting their behaviour. An Artificial Neural Network
was designed, trained and evaluated to predict churn directly from customer attributes, and its
predictions were then interpreted so that the drivers of churn could be explained rather than
merely detected.

| Metric | Result |
|---|---|
| Accuracy | 74.3% |
| Precision (Churn) | 51.1% |
| Recall (Churn) | 71.8% |
| F1-score (Churn) | 0.597 |
| ROC-AUC | 0.816 |

Tenure and monthly charges emerged as the two dominant drivers of churn, with customers in their
first twelve months at materially higher risk — particularly where those customers also carry a
high monthly bill.

**Location:** [`Stage_3/`](Stage_3/) — see [`Stage_3/README.md`](Stage_3/README.md) for the full
methodology, architecture, results and limitations.

---

## A Note on Methodological Honesty

While preparing Stage 3, the team discovered that the Stage 2 clustering had been performed on a
feature set that included the `Churn` column itself. The resulting clusters therefore encode the
outcome rather than discovering it, and one cluster consists entirely of churned customers.

Rather than quietly carrying that forward, the team excluded the `Cluster` label from the ANN's
inputs altogether and used it only afterwards as an independent check on the model's predictions.
The consequence is a more modest set of headline figures than would otherwise have been reported,
and the team regards that as the correct outcome. The issue, its implications and its remedy are
documented openly in `Stage_3/README.md` and in Section d of the Final Report.

---

## Reproducing the Analysis

```bash
git clone https://github.com/Deepika-cyber-lab/Churn_Analysis_Project.git
cd Churn_Analysis_Project/Stage_3
pip install -r requirements.txt
jupyter notebook Predictive_Modeling/ANN_Churn_Prediction.ipynb
```

Notebooks are committed in an executed state, so outputs and plots render on GitHub without any
local setup.

---

## Team — Group 6

| Member | Role |
|---|---|
| Deepika Birwal | Project Manager |
| Ramandeep Kaur | Data Engineer — data preprocessing |
| Sunidhi Chadha | Data Analyst — customer segmentation |
| Anjana Hari | Data Analyst — predictive modelling (ANN) |
| Gurnam Chopra | Business Analyst |

---

## Note on Data and Use

The dataset used in this project is provided for academic purposes as part of the Work Integrated
Learning unit. This repository is submitted as university coursework and is not intended for
production use.
