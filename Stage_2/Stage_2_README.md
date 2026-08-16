# Stage 2 — Data Preparation and Customer Segmentation

**Group 6 — Customer Churn Analysis**
Client: *Advanced Telecommunications Solutions (ATS)*
Work Integrated Learning · Jira project key **G6CAA**

---

## Overview

This stage covers data preparation, preprocessing, and unsupervised customer segmentation using
K-Means clustering. It produces the cleaned dataset and the train/test splits that Stage 3 (ANN
churn prediction) consumes, and the preprocessing pipeline established here was carried forward
into Stage 3 unchanged, which preserves continuity between the two pieces of analysis.

➡️ **Stage 3 continues this work:** see [`../Stage_3/`](../Stage_3/) for the predictive modelling,
evaluation results and Final Report.

---

## Folder Structure

```
Stage_2/
├── Dataset/
│   └── Dataset_ATS_v2.csv              # Raw dataset (7,043 customers, 10 columns)
│
├── Data_Preparation/
│   ├── Data_Preparation.ipynb          # Cleaning, encoding, scaling, train/test split
│   ├── preprocessed_dataset.csv        # Cleaned + encoded + scaled dataset
│   ├── X_train.csv
│   ├── X_test.csv
│   ├── y_train.csv
│   └── y_test.csv
│
├── Clustering_Analysis/
│   ├── Clustering_Analysis.ipynb       # Elbow method, K-Means, PCA, cluster labelling
│   └── clustered_dataset.csv           # Dataset with assigned cluster labels
│
├── Results/
│   ├── missing_values.png
│   ├── feature_distribution.png
│   ├── correlation_matrix.png
│   ├── elbow_method.png
│   ├── silhouette_score.png
│   ├── pca_projection.png
│   ├── cluster_distribution.png
│   └── cluster_profile_heatmap.png
│
├── README.md
└── requirements.txt
```

The `.gitignore` sits at the repository root rather than inside this folder, since it applies to
every stage.

---

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in this order:

1. `Data_Preparation/Data_Preparation.ipynb`
2. `Clustering_Analysis/Clustering_Analysis.ipynb`

---

## Deliverables (mapped to the project brief)

### 2-1 Data Preparation

- Handled missing data and encoded categorical variables
- Split the dataset into training and testing sets
- Applied scaling / normalisation

### 2-2 Clustering Analysis

- Identified the optimal number of clusters using the elbow method
- Trained a K-Means clustering model
- Visualised and labelled the resulting clusters for interpretation

---

## Dataset Notes

- 7,043 rows, 10 columns. Target: `Churn` (Yes/No).
- Class balance: approximately 26.5% churned (1,869) against 73.5% retained (5,174) — an imbalance
  addressed in Stage 3 through class weighting.
- 302 duplicate rows removed during preparation, leaving 6,741 unique customer records.
- Features: gender, SeniorCitizen, Dependents, tenure, PhoneService, MultipleLines, InternetService,
  Contract, MonthlyCharges.

---

## Note Added During Stage 3 — Target Leakage in the Clustering

While preparing Stage 3, the team identified that the K-Means clustering documented above was
performed on a feature set that included the `Churn` column itself. The resulting clusters therefore
encode churn status rather than discovering it — one cluster consists entirely of churned customers.

This does not invalidate the segmentation as a descriptive exercise, but it does mean the clusters
cannot be treated as independent predictors of churn. Accordingly, the `Cluster` label was excluded
from the ANN's input features in Stage 3 and used only afterwards as a post-hoc check on the model's
predictions. The team has chosen to record this openly here rather than leave the two stages
contradicting one another.

Full detail is given in [`../Stage_3/README.md`](../Stage_3/README.md) and in Section d of the
Final Report.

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

*Prepared by Group 6 for the Work Integrated Learning data analytics project (G6CAA).*
