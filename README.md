
# Liver Segmentation from MRI Using MONAI and PyTorch

## Project Overview

This project implements an end-to-end deep learning workflow for anatomical liver segmentation using arterial-phase magnetic resonance imaging (MRI) from the OpenSwissHCC dataset.

A 2D U-Net architecture was implemented using MONAI and PyTorch to investigate the feasibility of liver segmentation, with particular emphasis on medical image preprocessing, anatomical orientation, model implementation and quantitative segmentation evaluation.

## Complete Project Report

**[View the complete project report (MonAI.pdf)](./MonAI.pdf)**

The complete report contains the Python implementation, computational methodology, experimental outputs, additional visualisations, quantitative evaluation, conclusions and methodological limitations.


## Project Documentation

**[View the complete project report (MonAI.pdf)](./MonAI.pdf)**

The complete project report is available in this repository as `MonAI.pdf` and includes:

- Step-by-step computational workflow and Python code.
- MRI data exploration and preprocessing.
- Anatomical orientation and image–mask alignment verification.
- MONAI-based 2D U-Net implementation.
- Model training and validation outputs.
- Quantitative segmentation performance and learning curves.
- Probability threshold and per-slice performance analysis.
- MRI visualisations and segmentation boundary comparisons.
- Conclusions, methodological limitations and future research directions.


## Objectives

- Explore and preprocess NIfTI medical imaging data.
- Verify MRI geometry, anatomical orientation and image–mask alignment.
- Implement and train a 2D U-Net architecture using MONAI and PyTorch.
- Investigate the effect of probability thresholds on segmentation performance.
- Evaluate predicted liver boundaries against manual annotations.
- Establish a reproducible medical imaging segmentation workflow.

## Dataset

| Characteristic | Description |
|---|---|
| Dataset | OpenSwissHCC |
| Imaging modality | Arterial-phase MRI |
| Segmentation target | Anatomical liver |
| Patients | 1 |
| Axial slices | 72 |
| Training slices | 57 |
| Validation slices | 15 |
| Liver-containing validation slices | 7 |

## Computational Workflow

1. Loading NIfTI MRI images and manual liver annotations.
2. Verification of affine matrices, voxel spacing, anatomical orientation and image–mask alignment.
3. MRI intensity normalisation and spatial preprocessing.
4. MONAI dataset and DataLoader construction.
5. Implementation of a 2D U-Net architecture.
6. Configuration of the loss function and optimiser.
7. Model training and validation.
8. Probability threshold comparison.
9. Quantitative and per-slice segmentation evaluation.
10. Visualisation of predicted and manual segmentation boundaries.
11. Verification of anatomical orientation and segmentation alignment.
12. Model checkpointing and preservation of evaluation results.

## Model Configuration

| Parameter | Configuration |
|---|---|
| Architecture | 2D U-Net |
| Framework | MONAI and PyTorch |
| Trainable parameters | Approximately 1.62 million |
| Input dimensions | 256 × 256 pixels |
| Loss function | DiceCELoss |
| Optimiser | Adam |
| Training epochs | 16 |

## Results

| Evaluation metric | Result |
|---|---:|
| Final training loss | 1.6859 |
| Final validation loss | 1.6857 |
| Mean validation Dice at threshold 0.5 | 0.1048 |
| Mean validation Dice at threshold 0.7 | 0.8069 |
| Mean Dice at Epoch 6 (threshold 0.7) | 0.5285 |
| Mean Dice at Epoch 16 (threshold 0.7) | 0.8069 |
| Highest individual slice Dice | 0.9565 |

The reported mean Dice was calculated across seven liver-containing validation slices. The highest individual slice Dice was observed for slice 49.


## Segmentation Visualisations

### Figure 1. Predicted versus Manual Liver Segmentation

<p align="center">
  <img src="./MONAI_segmentation_comparison.png" width="650">
</p>

Comparison of manual liver boundaries (green) and MONAI U-Net predictions (red) for validation slice 49 after 16 training epochs.

**Individual slice Dice: 0.9565 | Probability threshold: 0.7**

---

### Figure 2. MRI and Manual Liver Annotation

![MRI and manual liver annotation](./MRI_manual_annotation.png)

Arterial-phase axial MRI and corresponding manual liver segmentation boundary, displayed using the radiological orientation convention.

---

### Figure 3. U-Net Predicted Probability Map

![U-Net liver probability map](./liver_probability_map.png)

Visualisation of the predicted liver probability distribution, supporting the investigation of segmentation threshold sensitivity.

---

### Figure 4. Training and Validation Loss

<p align="center">
  <img src="./training_validation_loss.png" width="650">
</p>
Training and validation DiceCE loss curves during the first six epochs of model training. Both losses progressively decrease, demonstrating successful optimisation without evident training–validation divergence during this interval.

---

### Figure 5. Anatomical Orientation and Spatial Verification

![MRI orientation verification](./MRI_orientation_verification.png)

Comparison of the original NIfTI MRI and resized MONAI input to verify anatomical orientation and image–mask correspondence.

---



## Key Findings

- The 2D U-Net demonstrated within-patient liver segmentation learning.
- Segmentation overlap improved during training at a probability threshold of 0.7.
- Segmentation performance was strongly dependent on the probability threshold.
- Segmentation accuracy varied with the size of the annotated liver region, particularly in peripheral slices.
- Visual assessment of segmentation boundaries complemented quantitative evaluation.
- Verification of NIfTI geometry and anatomical orientation supported the interpretation of segmentation visualisations.

## Limitations

- **Single-patient design:** The analysis was restricted to one MRI volume.
- **Slice-level validation:** Training and validation slices originated from the same patient, preventing independent patient-level evaluation.
- **Restricted Dice evaluation:** Mean Dice was calculated across seven liver-containing validation slices rather than the complete MRI volume.
- **Liver-negative slices:** The reported mean Dice did not establish the model's ability to suppress false-positive predictions in liver-negative slices.
- **Exploratory threshold selection:** The probability threshold of 0.7 was selected using validation data without independent test-set confirmation.
- **Spatial resolution:** Resizing may affect fine anatomical details and segmentation boundaries.
- **Limited training duration:** Model convergence and optimal hyperparameter configurations were not systematically established.
- **Two-dimensional architecture:** Individual slices were processed without explicit modelling of three-dimensional anatomical continuity.
- **Generalisability:** Performance on additional patients and different MRI acquisition protocols remains unassessed.

The results demonstrate technical feasibility and within-patient segmentation learning rather than generalisation to unseen patients or clinical applicability.

## Technical Competencies Demonstrated

- Medical image processing and NIfTI data handling.
- Anatomical orientation and spatial correspondence verification.
- MONAI preprocessing transforms.
- PyTorch dataset and DataLoader implementation.
- Deep learning architecture configuration.
- Training and validation loop implementation.
- Loss function configuration and optimisation.
- Segmentation probability threshold analysis.
- Quantitative segmentation evaluation.
- Medical image visualisation.
- Model checkpointing.
- Critical assessment of experimental design and validation strategies.

## Technologies

- Python
- PyTorch
- MONAI
- NiBabel
- NumPy
- Matplotlib
- Jupyter Notebook

## Project Documentation

The accompanying PDF contains the complete computational workflow, code implementation, experimental outputs, MRI visualisations, segmentation comparisons, conclusions and methodological limitations.

## Future Directions

- Multi-patient training with independent patient-level training, validation and test splits.
- Paired image and mask data augmentation.
- Alternative loss functions and hyperparameter optimisation.
- Probability calibration and independent threshold validation.
- Comparison of 2D and 3D segmentation architectures.
- Reconstruction and evaluation of volumetric segmentation masks.
- Expanded segmentation evaluation using Dice, IoU, precision, recall, specificity, HD95, ASSD and relative liver volume error.
- Assessment of false-positive segmentation in liver-negative slices.
- Independent external validation.

## Data Availability and Attribution

The imaging data and reference segmentation annotations used in this project originate from the publicly available OpenSwissHCC dataset.

- **Dataset:** [OpenSwissHCC – Zenodo](https://doi.org/10.5281/zenodo.21992461)
- **Associated publication:** [Cazzagon et al. (2026), Scientific Data](https://doi.org/10.1038/s41597-026-08506-3)
- **Dataset licence:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

The CC BY 4.0 licence permits sharing, redistribution and adaptation of the dataset, provided appropriate attribution is maintained.

The MRI visualisations presented in this repository are derived from OpenSwissHCC. Image preprocessing, resizing, segmentation predictions, probability maps and analytical visualisations were performed as part of this independent computational research project.

The original dataset creators are gratefully acknowledged.


## References

1. Cazzagon, V., et al. (2026). A multiparametric liver MRI dataset with multiple tumor and liver segmentations of pre-treatment hepatocellular carcinomas. *Scientific Data*.
   https://doi.org/10.1038/s41597-026-08506-3

2. Cazzagon, V., et al. (2026). OpenSwissHCC: A multiparametric liver MRI dataset with multiple tumor and liver segmentations of pre-treatment hepatocellular carcinomas. *Zenodo*.
   https://doi.org/10.5281/zenodo.21992461

3. Cardoso, M. J., et al. (2022). MONAI: An open-source framework for deep learning in healthcare. *arXiv:2211.02701*.
   https://doi.org/10.48550/arXiv.2211.02701

4. Ronneberger, O., Fischer, P., & Brox, T. (2015). U-Net: Convolutional networks for biomedical image segmentation. *Medical Image Computing and Computer-Assisted Intervention (MICCAI)*, 234–241.
   https://doi.org/10.1007/978-3-319-24574-4_28

5. Paszke, A., et al. (2019). PyTorch: An imperative style, high-performance deep learning library. *Advances in Neural Information Processing Systems*, 32.
   https://arxiv.org/abs/1912.01703

6. Kingma, D. P., & Ba, J. (2015). Adam: A method for stochastic optimization. *International Conference on Learning Representations (ICLR)*.
   https://arxiv.org/abs/1412.6980

### Software and Documentation

- [MONAI](https://monai.io/)
- [MONAI Documentation](https://docs.monai.io/)
- [PyTorch](https://pytorch.org/)
- [NiBabel](https://nipy.org/nibabel/)
- [OpenSwissHCC Dataset](https://zenodo.org/records/21992461)

## Related Project

Hepatocellular Carcinoma Segmentation from Multiphasic MRI Using nnU-Net v2.

## Research Disclaimer

This project is an independent computational research exercise intended for research and educational purposes. It is not a clinically validated segmentation tool.

## Author

**Dr. Parul Kulshreshtha, PMP**

PhD Biotechnology  
MSc Cancer Genomics and Data Science  
Machine Learning Researcher
