# Ovarian Tumour Segmentation on Contrast-Enhanced CT

3D nnU-Net segmentation of ovarian tumours, evaluated internally and on a separate external cohort. These results were presented at a conference in 2026; the full project (histotype/FIGO characterisation) remains in progress and unpublished.

## Results
- 419 expert-reviewed tumour masks curated
- Patient-grouped five-fold cross-validation: 270 CT examinations from 242 patients
- Internal performance: mean Dice 0.854, median Dice 0.904 (IQR 0.830–0.951)
- External cohort (64 patients): mean Dice 0.746

The internal-to-external drop is the focus of my ongoing work on trustworthy medical imaging AI: why strong internal performance does not always transfer across cohorts, and how to detect and report those failures honestly.

## Methods
- 3D full-resolution residual-encoder nnU-Net v2
- Patient-grouped cross-validation (no patient appears in both training and validation)
- Expert-reviewed manual tumour delineation and mask quality control
- Separate external cohort for generalisation assessment

## Data and code availability
No patient data is included in this repository. Data access requires institutional approval. Code is not publicly released at this stage; researchers interested in the code or collaboration are welcome to contact Michael Opoku Mbroh at michaelopokumbroh@gmail.com.

## Acknowledgements
This work is conducted under the supervision of Prof. Cheng-Ting Shih, China Medical University, Taiwan.
