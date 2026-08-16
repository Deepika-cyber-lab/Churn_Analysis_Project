# Customer Churn Analysis — Stage 2: Data Preparation & Clustering

Advanced Telecommunications Solutions — Customer Churn Analysis Project.

This stage covers data preparation, preprocessing, and unsupervised customer
segmentation using K-Means clustering. It produces the cleaned dataset and the
train/test splits that Stage 3 (ANN churn prediction) consumes.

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
├── requirements.txt
└── .gitignore
```

## How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

Run the notebooks in this order:
1. `Data_Preparation/Data_Preparation.ipynb`
2. `Clustering_Analysis/Clustering_Analysis.ipynb`

## Deliverables (mapped to the project brief)

**2-1 Data Preparation**
- Handled missing data and encoded categorical variables
- Split dataset into training and testing sets
- Applied scaling / normalisation

**2-2 Clustering Analysis**
- Identified the optimal number of clusters using the elbow method
- Trained a K-Means clustering model
- Visualised and labelled the resulting clusters for interpretation

## Dataset Notes

- 7,043 rows, 10 columns. Target: `Churn` (Yes/No).
- Class balance: ~26.5% churned (1,869) vs ~73.5% retained (5,174) — imbalance to be
  addressed in Stage 3.
- 302 duplicate rows removed during preparation.
- Features: gender, SeniorCitizen, Dependents, tenure, PhoneService, MultipleLines,
  InternetService, Contract, MonthlyCharges.
