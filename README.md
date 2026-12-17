# Ovarian Tumour Segmentation on Contrast-Enhanced CT

3D nnU-Net segmentation of ovarian tumours, evaluated with patient-grouped cross-validation. These results were presented at a conference in 2026; the full project (histotype/FIGO characterisation) remains in progress and unpublished.

## Results
- 419 expert-reviewed tumour masks curated
- Patient-grouped five-fold cross-validation: 270 CT examinations from 242 patients
- Internal performance: mean Dice 0.854, median Dice 0.904 (IQR 0.830–0.951)
- 79% of cases achieved Dice ≥ 0.80; 51% achieved Dice ≥ 0.90
- Mean Dice across histological subgroups ranged from 0.806 to 0.909

Consistent performance across folds and histological subgroups demonstrates segmentation performance under internal cross-validation; generalisation to external cohorts is part of my ongoing work.

## Methods
- 3D full-resolution residual-encoder nnU-Net v2
- Patient-grouped cross-validation (no patient appears in both training and validation)
- Expert-reviewed manual tumour delineation and mask quality control

## Data and code availability
No patient data is included in this repository. Data access requires institutional approval. Code is not publicly released at this stage; researchers interested in the code or collaboration are welcome to contact Michael Opoku Mbroh at michaelopokumbroh@gmail.com.

## Conference abstract
Mbroh, M. O., Huang, C.-C., & Shih, C.-T. "Segmentation of ovarian tumors from CT images using a 3D full-resolution residual encoder nnU-Net." Conference abstract O-AI-004, proceedings hosted by Central Taiwan University of Science and Technology (rad.w5.ctust.edu.tw), 2026.

[Conference proceedings (PDF)](https://rad.w5.ctust.edu.tw/var/file/5/1005/img/819/385872705.pdf)

## Acknowledgements
This work is conducted under the supervision of Prof. Cheng-Ting Shih, China Medical University, Taiwan.
