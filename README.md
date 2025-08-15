# Enhancing All-Cause Hospital Readmission Predictions: Integration of Structured and ClinicalT5-Processed Unstructured Data

> **Hybrid AI for better healthcare** — Predicting 30-day hospital readmissions by combining structured EHR data with ClinicalT5-processed clinical notes.

## Overview
This repository accompanies the MSc Applied Data Science dissertation:  
**Enhancing All-Cause Hospital Readmission Predictions: Exploring Integration of Structured and T5-Processed Unstructured Data**.  

The work investigates how combining **structured Electronic Health Record (EHR) data** with **unstructured clinical notes**—processed using **ClinicalT5**—can improve prediction of **30-day hospital readmissions**.  
The approach is evaluated using the **MIMIC-IV** dataset and compared against a text-only baseline (**PubMedBERT**).

## Key Features
- **Hybrid data integration**: Combines demographics, vital signs, and diagnoses with ClinicalT5-processed clinical notes.
- **Transformer-based text embeddings**: Fine-tuned ClinicalT5 on 200-word chunks of clinical notes to preserve context and detail.
- **Multiple classifier experiments**: Neural Network, XGBoost, LightGBM, Voting Classifier.
- **Comparative baseline**: PubMedBERT fine-tuned on truncated text.
- **Improved predictive performance**: Integrated models achieved higher precision and balanced recall.

## Dataset
- **Source**: [MIMIC-IV](https://physionet.org/content/mimiciv/) and [MIMIC-IV-Note](https://physionet.org/content/mimic-iv-note/)  
- **Content**:  
  - *Structured*: patient demographics, admission details, vital signs, diagnoses.  
  - *Unstructured*: radiology reports, diagnoses descriptions.  
- **Processing**:  
  - Filtered for emergency readmissions within 30 days.  
  - Removed deceased patients.  
  - Handled missing values and balanced classes via subsampling.  
  - Segmented clinical notes into 200-word chunks.  
  - Encoded categorical variables and scaled numerical features.

## Methodology Summary
1. **Data integration**: Combined structured EHR data with ClinicalT5 embeddings of segmented clinical notes.
2. **Embedding extraction**: Used ClinicalT5-Scratch (trained on MIMIC-III & IV) with mean pooling on decoder hidden states.
3. **Model training**: Evaluated Neural Network, XGBoost, LightGBM, and Voting Classifier.
4. **Baseline comparison**: Benchmarked against PubMedBERT (text-only model).
5. **Evaluation metrics**: Accuracy, Precision, Recall, Specificity, AUROC.

## Results
| Model                                   | Accuracy | Precision | Recall | Specificity | AUROC |
|----------------------------------------|----------|-----------|--------|-------------|-------|
| **PubMedBERT (Text only)**             | 0.6789   | 0.6892    | 0.6789 | 0.6783      | 0.7251 |
| **ClinicalT5 + Structured (LightGBM)** | 0.7116   | 0.7273    | 0.7116 | 0.7113      | 0.7649 |
| **ClinicalT5 + Structured (XGBoost)**  | 0.7104   | 0.7258    | 0.7104 | 0.7100      | 0.7633 |
| **ClinicalT5 + Structured (Voting)**   | 0.7075   | 0.7233    | 0.7075 | 0.7071      | 0.7603 |
| **ClinicalT5 + Structured (Neural Net)**| 0.6936  | 0.7093    | 0.6936 | 0.6931      | 0.7456 |

**Key finding**: All integrated models outperformed the text-only baseline, with **LightGBM** achieving the highest AUROC.

## Citation
If you reference this work, please cite:
```bibtex
@mastersthesis{tile2024,
  title={Enhancing All-Cause Hospital Readmission Predictions: Exploring Integration of Structured and T5-Processed Unstructured Data},
  author={Tile, Joy D.},
  year={2024},
  school={Anglia Ruskin University}
}
