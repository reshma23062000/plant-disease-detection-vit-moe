# Plant Disease Classification using Vision Transformer and Mixture of Experts (ViT-MoE)

## Overview

This project explores plant disease classification using a Vision Transformer (ViT) integrated with a Mixture of Experts (MoE) architecture.

The objective is to classify plant leaf diseases and evaluate model performance across controlled and real-world image datasets.

## Datasets

### 1. PlantVillage
- Original images: 43,444
- Representative images selected: 7,521
- Number of classes: 38
- Training images: 6,016
- Validation images: 752
- Testing images: 753

### 2. PlantDoc
- Total available test images: 236
- Mapped evaluation images: 146
- Excluded images: 90
- Evaluated across 17 mapped classes.

## Experimental Results

### PlantVillage Test Results

| Metric | Score |
|---|---:|
| Accuracy | 99.20% |
| Macro Precision | 99.28% |
| Macro Recall | 99.21% |
| Macro F1-score | 99.22% |
| Macro ROC-AUC | 1.0000 |
| Weighted ROC-AUC | 1.0000 |

### PlantDoc Cross-Dataset Results

| Metric | Score |
|---|---:|
| Accuracy | 37.67% |
| Macro Precision | 46.27% |
| Macro Recall | 36.39% |
| Macro F1-score | 34.20% |
| Macro ROC-AUC | 0.8511 |
| Weighted ROC-AUC | 0.8513 |

**Observation:** The model achieves high accuracy on PlantVillage but shows lower classification performance on PlantDoc. This highlights the challenge of cross-dataset generalization under real-world image conditions.

## Methodology

1. Dataset preparation and preprocessing.
2. Representative image selection from PlantVillage.
3. Feature extraction and dimensionality reduction.
4. Vision Transformer-based feature learning.
5. Mixture of Experts-based classification.
6. Evaluation on PlantVillage and PlantDoc.
7. Performance analysis using classification metrics.

## Technologies Used

- Python
- PyTorch
- Torchvision
- Vision Transformer (ViT)
- Mixture of Experts (MoE)
- Scikit-learn
- NumPy
- Pandas
- Matplotlib
- Seaborn

## Repository Structure

```text
plant-disease-detection-vit-moe/
│
├── PlantDieseaseClassification.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone or download this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required dependencies.
4. Configure the dataset paths.
5. Run the notebook cells sequentially.

## Limitations

- PlantDoc evaluation uses 146 mapped images from the available 236 test images.
- Performance differs significantly between PlantVillage and PlantDoc.
- Further work is needed to improve generalization to real-world plant images.

## Note

The reported results correspond to the experiments documented in this repository's notebook. PlantVillage and PlantDoc results are reported separately.
