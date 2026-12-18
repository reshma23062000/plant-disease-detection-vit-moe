# Plant Disease Classification using Vision Transformer and Mixture of Experts (ViT-MoE)

## Project Overview
This project focuses on plant disease classification using deep learning and computer vision techniques. It explores a Vision Transformer (ViT) architecture combined with a Mixture of Experts (MoE) approach to classify plant leaf diseases.

## Datasets
- **PlantVillage:** Used for model training and evaluation.
- **PlantDoc:** Used for evaluation on real-world plant images.

## Experimental Results

| Dataset | Accuracy |
|---|---:|
| PlantVillage | 99.20% |
| PlantDoc | 37.67% |

The results show a performance difference between the two datasets, highlighting the challenge of generalizing from controlled images to real-world plant images.

## Technologies Used
- Python
- Deep Learning
- Computer Vision
- Vision Transformer (ViT)
- Mixture of Experts (MoE)
- Jupyter Notebook

## Repository Structure
```text
plant-disease-detection-vit-moe/
│
├── PlantDieseaseClassification.ipynb
└── README.md
```

## How to Run
1. Download or clone this repository.
2. Open the notebook using Google Colab or Jupyter Notebook.
3. Install the required dependencies.
4. Configure the dataset paths.
5. Run the notebook cells sequentially.

## Note
The reported accuracy values correspond to the experiments documented in the notebook. PlantVillage and PlantDoc results are reported separately because they represent different evaluation datasets.
