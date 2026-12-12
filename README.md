# Cable Damage Detection Using DINOv2

## Project Overview

This project investigates cable damage detection using pretrained visual feature extractors and a PatchCore-style anomaly detection framework.

The study compares ResNet50 and DINOv2 feature representations and evaluates their performance in image-level anomaly detection and pixel-level defect localization.

The experiments are conducted using the CableInspect-AD dataset.

## Research Objectives

- Implement a PatchCore-style anomaly detection approach using ResNet50.
- Implement the same general approach using DINOv2.
- Compare both feature extractors for cable damage detection.
- Investigate DINOv2 anomaly scoring strategies.
- Evaluate whether combining both models improves defect localization.

## Dataset

The experiments use the CableInspect-AD dataset, containing cable images from three cable types and seven defect categories.

The dataset is not included in this repository. Users must obtain it separately and configure the dataset paths in the notebooks.

## Methodology

Both approaches use frozen pretrained feature extractors and a memory bank of normal patch descriptors.

- **ResNet50:** ImageNet-pretrained convolutional feature extractor.
- **DINOv2:** Self-supervised Vision Transformer (ViT-S/14).
- **Anomaly detection:** Nearest-neighbour distance between image patch descriptors and normal memory-bank features.
- **Evaluation:** Image-level AUROC and Average Precision, and pixel-level AUROC.

Additional experiments investigate image-level scoring optimization and fusion of ResNet50 and DINOv2 anomaly maps.

## Repository Structure

```text
    01_dataset_preparation.ipynb
    02_resnet50_baseline.ipynb
    03_dinov2_baseline.ipynb
    04_model_comparison.ipynb
    05_qualitative_analysis.ipynb
    06_scoring_optimization.ipynb
    07_final_test_evaluation.ipynb
    08_fusion_validation.ipynb
    09_fusion_test_evaluation.ipynb
    10_chapter4_results_and_visualization.ipynb
```

## Experimental Results

| Approach | Image AUROC | Image AP | Pixel AUROC |
|---|---:|---:|---:|
| ResNet50 baseline | 0.8372 | 0.8365 | 0.9510 |
| DINOv2 baseline | 0.8819 | 0.8874 | 0.9304 |
| DINOv2 optimized scoring | 0.9034 | 0.9125 | — |
| 50/50 fusion | 0.8892 | 0.8980 | 0.9604 |

The results show that DINOv2 improves image-level anomaly detection, while ResNet50 provides stronger standalone pixel-level localization. Combining both anomaly maps achieves the highest pixel-level AUROC among the evaluated configurations.

## Reproducibility

The notebooks are organized in experimental order, from dataset preparation and baseline implementations to model comparison, scoring optimization, and final evaluation.

The experiments were conducted using Kaggle notebooks. A compatible Python environment, access to the dataset, and the required pretrained model weights are needed to reproduce the results.

The random seed and experimental configurations are defined in the notebooks.

## Author

Master's research project in Applied Informatics.

**Research topic:** Cable Damage Detection Using DINOv2-Based Visual Anomaly Detection.
