# AR Image Quality Assessment Using Siamese Feature Learning

## Authors & Supervision

- **Author:** Nourelhouda Mestar
- **Supervisor:** Professor S. Fezza

---

## Overview

This project presents a deep learning framework for Augmented Reality (AR) Image Quality Assessment.

Unlike traditional image quality assessment methods, the proposed approach jointly analyzes:

- Background Image (IB)
- Superimposed Image (IS)
- Distorted AR Image (IARD)

The model learns the relationships between these three inputs and predicts the Mean Opinion Score (MOS), which reflects perceived visual quality.

---

## Methodology

### Feature Extraction

Three ResNet50 branches with shared weights are used to extract deep visual features:

- fB from the background image
- fS from the superimposed image
- fARD from the distorted AR image

### Feature Fusion

The extracted features are combined as:

`[fS, fS − fB, fS − fARD]`

This representation captures:

- Visual content information
- Difference between virtual content and background
- Difference between virtual content and distorted rendering

### Quality Prediction

The fused feature vector is fed into a Multi-Layer Perceptron (MLP) that predicts the Mean Opinion Score (MOS).

---

## Architecture

```text
IB   ──► ResNet50 ──► fB
IS   ──► ResNet50 ──► fS
IARD ──► ResNet50 ──► fARD

Feature Fusion:
[fS, fS-fB, fS-fARD]

          │
          ▼

         MLP

          │
          ▼

         MOS