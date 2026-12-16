<p align="center">
  <img src="Odarve_Love_DS211_Research Poster.png" alt="PRESENSE Research Poster" width="800">
</p>

# PRESENSE

### Camera-Free Room Occupancy Detection: Evaluating Minimal Environmental Sensor Combinations Through Logistic Regression

**Author:** Love Romelyn Odarve  
**Course:** DS211 - Linear and Nonlinear Models  
**Program:** BS Data Science - 2B  
**Institution:** University of Science and Technology of Southern Philippines, CDO

## Overview

PRESENSE is a research investigation that evaluates whether fewer environmental sensor types can reliably detect room occupancy without camera-based monitoring.

Using **10,129** observations from the UCI Room Occupancy Estimation dataset, five logistic regression models were compared based on model stability, predictive performance, and probability quality.

## Key Findings

The selected model, M2, uses CO₂ and average temperature. On the testing date containing both occupancy classes, it achieved:

- Accuracy: 92.88%
- Sensitivity: 87.07%
- Specificity: 95.31%
- F1-score: 87.82%

The model also achieved 96.53% pooled accuracy across both testing dates. However, one testing date contained no occupied observations.

The findings suggest that simpler sensor combinations may support future camera-free occupancy monitoring, subject to further real-world validation.

## Repository Contents

- **Research Poster** — Final A1 research poster.
- **Reproducible Analysis (.Rmd)** — R code, statistical calculations, visualizations, and interpretations.
- **Analytical Report (.pdf)** — Knitted research report.
- **Occupancy_Estimation.csv** — Original dataset.
- **logo.png** — Image used in the analytical report's cover page.

## Reproducibility

1. Download or clone this repository.
2. Open the R Markdown file in RStudio.
3. Ensure that the dataset and logo are in the same directory as the R Markdown file.
4. Knit the document to PDF using R Markdown and a working LaTeX installation.

## Tools Used

- R and RStudio: Statistical analysis and modeling
- R Markdown: Reproducible research documentation
- Canva Pro: Research poster design and visual presentation
- GitHub: Research documentation and accessibility

## Dataset Source

Singh, A., & Chaudhari, S. Room Occupancy Estimation. UCI Machine Learning Repository.

https://doi.org/10.24432/C5P605

The dataset is available under the Creative Commons Attribution 4.0 International license.

## Acknowledgment

This research was prepared as an individual Performance Innovative Task for DS211: A Research Poster Exhibition. 

AI-assisted support is acknowledged in the analytical report.

---

*Smarter buildings don't always need more sensors.*
