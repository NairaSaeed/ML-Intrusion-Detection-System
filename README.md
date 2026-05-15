# ML-Based Intrusion Detection System (IDS)

### Network Traffic Analysis for DDoS Attack Detection

**Project Type:** Cybersecurity / Machine Learning / Intrusion Detection  
**Dataset:** CIC-DDoS2019  
**Main Model:** Random Forest Classifier  
**Task:** Binary classification — Benign vs. Attack

\---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Objectives](#objectives)
3. [Dataset](#dataset)
4. [Repository Structure](#repository-structure)
5. [Machine Learning Pipeline](#machine-learning-pipeline)
6. [Models Used](#models-used)
7. [Model Performance](#model-performance)
8. [Feature Importance](#feature-importance)
9. [Installation](#installation)
10. [How to Run](#how-to-run)
11. [Generated Model Assets](#generated-model-assets)
12. [Report \& Documentation](#report--documentation)
13. [Limitations](#limitations)
14. [Future Work](#future-work)
15. [Author](#author)

\---

## Project Overview

This project presents a machine learning-based Intrusion Detection System (IDS) for detecting malicious network traffic, especially DDoS-related attack patterns. The system uses flow-level network traffic features from the CIC-DDoS2019 dataset and trains supervised machine learning models to classify traffic as either **Benign** or **Attack**.

The project focuses on the full machine learning workflow, including dataset preprocessing, feature cleaning, model training, evaluation, comparison, and model asset export.

\---

## Objectives

The main objectives of this project are:

* Build a machine learning model for network intrusion detection.
* Detect DDoS attack traffic using flow-level statistical features.
* Compare a baseline Decision Tree model with a Random Forest ensemble model.
* Reduce overfitting using controlled model parameters and class balancing.
* Evaluate performance using accuracy, precision, recall, F1-score, ROC-AUC, and confusion matrices.
* Export the trained Random Forest model, scaler, and selected features for reuse.

---

## Dataset

This project uses the **CIC-DDoS2019 Dataset** from the **Canadian Institute for Cybersecurity (CIC)**.

Dataset source:

[CIC-DDoS2019 Dataset — Canadian Institute for Cybersecurity](https://www.unb.ca/cic/datasets/ddos-2019.html)

The dataset contains benign and DDoS attack traffic, including CSV flow-based features extracted using CICFlowMeter. These features are used to train and evaluate the machine learning-based intrusion detection model.

After downloading the dataset, place the CSV file in the project dataset folder, for example:

```text
Dataset/cicddos2019_dataset.csv
## Repository Structure

```text
ML-Based-IDS/
├── IDS\\\_ML.ipynb                 # Main notebook for preprocessing, training, and evaluation
├── IDS\\\_Report.pdf               # Final project report
├── export\\\_model\\\_assets.py        # Script to train/export model assets
├── requirements.txt             # Python dependencies
├── sample\\\_traffic.csv            # Sample network traffic data for testing/reference
│
├── rf\\\_ids\\\_model.pkl              # Exported Random Forest model
├── scaler.pkl                    # Exported StandardScaler object
├── top\\\_features.txt              # Feature names used by the model
│
└── README.md                     # Project documentation
```

\---

## Machine Learning Pipeline

The project follows these main steps:

1. **Load Dataset**

   * Load the CIC-DDoS2019 traffic dataset.
   * Strip whitespace from column names.
2. **Data Cleaning**

   * Replace infinite values with missing values.
   * Fill missing values using column medians.
   * Remove zero-variance features.
3. **Label Processing**

   * Convert traffic labels into binary classes:

     * `BENIGN` → Benign
     * All other labels → Attack
4. **Train/Test Split**

   * Split the dataset into training and testing sets.
   * Use stratification to preserve class distribution.
5. **Feature Scaling**

   * Apply `StandardScaler` to numerical features.
   * Fit the scaler only on the training data to avoid data leakage.
6. **Model Training**

   * Train Decision Tree as a baseline model.
   * Train Random Forest as the final ensemble model.
7. **Evaluation**

   * Compare models using standard classification metrics.
   * Analyze confusion matrices, ROC curves, precision-recall curves, and training/testing error gaps.
8. **Asset Export**

   * Save the trained Random Forest model.
   * Save the scaler.
   * Save the selected feature names.

\---

## Models Used

|Model|Purpose|
|-|-|
|Decision Tree|Baseline interpretable classifier|
|Random Forest|Final ensemble classifier with stronger generalization|

The Random Forest model was selected as the main model because it achieved slightly better performance and generalization than the Decision Tree baseline.

\---

## Model Performance

According to the final project report, both models achieved very strong detection performance on the CIC-DDoS2019 dataset.

|Metric|Decision Tree|Random Forest|
|-|-:|-:|
|Test Accuracy|99.91%|99.93%|
|Precision|100.00%|99.99%|
|Recall|99.88%|99.91%|
|F1-Score|99.94%|99.95%|
|Testing Error|0.0009|0.0007|
|5-Fold CV F1|0.9979 ± 0.0003|0.9984 ± 0.0002|

The Random Forest model achieved the best overall performance and was selected for final export.

\---

## Feature Importance

The Random Forest feature importance analysis showed that flow-level rate and packet statistics were among the strongest indicators for DDoS detection.

Important feature examples include:

* Flow Packets/s
* Flow Bytes/s
* Packet Length Mean
* SYN Flag Count
* Forward Packet Length features
* Average Packet Size

These features help capture high-rate traffic behavior that is commonly associated with DDoS attacks.

\---

## Installation

Clone the repository:

```bash
git clone https://github.com/NairaSaeed/ML-Intrusion-Detection-System.git
cd ML-Intrusion-Detection-System
```

Create a virtual environment:

```bash
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows PowerShell
.venv\\\\Scripts\\\\Activate.ps1
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

\---

## How to Run

### Option 1 — Run the Notebook

Open the main notebook:

```bash
jupyter notebook IDS\\\_ML.ipynb
```

Then run the notebook cells step by step to reproduce the preprocessing, training, evaluation, and visualizations.

### Option 2 — Export Model Assets

To regenerate the trained model assets, run:

```bash
python export\\\_model\\\_assets.py
```

This script trains the Random Forest model and exports the model files.

\---

## Generated Model Assets

After training/exporting, the project produces these files:

|File|Description|
|-|-|
|`rf\\\_ids\\\_model.pkl`|Trained Random Forest IDS model|
|`scaler.pkl`|StandardScaler used to normalize numerical features|
|`top\\\_features.txt`|List of feature names expected by the model|

These assets allow the trained model to be reused without retraining from scratch.

\---

## Report \& Documentation

A full project report is included in the repository:

```text
IDS\\\_Report.pdf
```

\---

## Limitations

* The model is trained on CIC-DDoS2019 and may need retraining for newer attack patterns.
* The system performs binary classification only: Benign vs. Attack.
* It does not identify the exact DDoS subtype.
* Flow-level features may not capture all packet-level temporal behaviors.
* Model performance may decrease on real-world traffic that differs from the training dataset.

\---

## Future Work

Possible improvements include:

* Extend the system to multi-class attack classification.
* Compare Random Forest with XGBoost, 1D-CNN, or LSTM models.
* Add online or incremental learning for adapting to new traffic patterns.
* Include more recent datasets for better real-world generalization.
* Deploy the trained IDS model in a real-time network monitoring pipeline.



