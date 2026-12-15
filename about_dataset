# MedSAM2 — About Datasets and Training

This guide explains the datasets, data sizes, preprocessing workflows, and training details available for **MedSAM2** (*Segment Anything in 3D Medical Images and Videos*, Ma et al., 2025) based on our current project notes.

Official resources referenced in the notes:
- **Code, weights, and datasets:** `https://github.com/bowang-lab/MedSAM2`
- **Dataset catalog:** `https://medsam-datasetlist.github.io`
- **3D Slicer plugin:** `https://github.com/bowang-lab/MedSAMSlicer`

---

## About Datasets

### 1. CT Lesions (`DeepLesion` / `CT_DeepLesion-MedSAM2`)
- **What it is:** A CT lesion dataset built on **DeepLesion** with 2D bounding box annotations (based on RECIST longest and longest perpendicular diameters) on the key slice where the lesion reaches its maximum 2D diameter.
- **How much data:**
  - **Base DeepLesion dataset:** 32,735 lesions across 32,120 CT slices from 10,594 studies and 4,427 unique patients.
  - **Human-in-the-Loop (HITL) annotation study:** 5,000 CT lesions annotated across three iterative rounds (500 in round 1, 1,500 in round 2, and 3,000 in round 3), prioritizing lesions with a minimum diameter of **25 mm** because larger lesions take longer to annotate manually.
  - **Broader CT figure in MedSAM2 summary:** 363k 3D image-mask pairs reported for CT (out of 455,133 total 3D pairs across CT, MRI, and PET).
- **Preprocessing and annotation workflow:**
  - MedSAM2 generates a 2D segmentation mask on the key slice; two radiology students manually revise the mask and define the top and bottom slices, followed by review from a senior radiologist (10+ years of experience).
  - **Concatenation trick:** 8 preprocessed lesion images are joined along the axial plane into a single 3D volume so annotators can view 8 lesions together and avoid adjusting window level and width repeatedly per lesion.
  - **Spatial handling:** Axial plane resampled to `512 x 512` (third-order spline interpolation for images, nearest-neighbor for masks); out-of-plane spacing `< 3 mm` is resampled to `3 mm`; scans without measurable lesions or with out-of-plane spacing `> 5 mm` are excluded; revised scans are split back and resampled to their original shape.

### 2. Multi-Phase Liver MRI Lesions (`LLD-MMRI` / `LLD-MMRI-MedSAM2`)
- **What it is:** A multi-phase liver MRI dataset covering **7 liver lesion types** (hepatocellular carcinoma, intrahepatic cholangiocarcinoma, liver metastases, hepatic cysts, hepatic hemangioma, focal nodular hyperplasia, and hepatic abscess) across **8 MRI scans/phases** per lesion (non-contrast, arterial, venous, delay, T2-weighted, diffusion-weighted, T1 in-phase, and T1 out-of-phase).
- **How much data:**
  - **498 unique patients** with 8 scans each = **3,984 cases/lesions** in the LLD-MMRI annotation study (498 in round 1, 996 in round 2, and 2,490 in round 3).
  - **Broader MRI figure in MedSAM2 summary:** 77k 3D image-mask pairs reported for MRI.
- **Preprocessing and annotation workflow:**
  - MedSAM2 is run separately with 3D bounding box prompts (propagating from the median slice) and slice-wise 2D bounding box prompts, using the DSC difference between them to spot hard cases (choosing the lowest-DSC scan per patient in rounds 1 and 2).
  - During manual revision (two radiology students plus senior radiologist review), images are resampled to `352 x 352`, **5** preprocessed lesion scans are combined into one volume for efficiency, and slice-wise 2D box-based results are used for revision because they gave higher accuracy than 3D box propagation.

### 3. Cardiac Ultrasound / Echocardiography Video (`RVENet` / `RVENet-MedSAM2`)
- **What it is:** An echocardiography video dataset based on **RVENet**, following the **CAMUS** annotation protocol to delineate the left ventricle, myocardium, and left atrium across video frames.
- **How much data:**
  - **3,583 echocardiography videos** from **831 unique patients**.
  - **Broader video/ultrasound figures in MedSAM2 summary:** 75k video frames reported in the dataset summary, and **251,550** echocardiogram/ultrasound frames in the HITL annotation study.
- **Evaluation note:** Metrics are calculated per frame and averaged to get video-level scores.

### 4. Other Datasets and Formats Mentioned in the Notes
- **LUNA25-MedSAM2:** Mentioned as a CT lung lesion dataset in the MedSAM2 repository updates (`20250423`), with exact counts/splits not listed in our current notes.
- **FLARE25 / `.npz` RECIST format:** Used in training and inference examples (`.npz` files containing `imgs` `(D, W, H)`, binary `recist` markers on the middle tumor slice, and `gts` ground-truth masks).
- **Other comparison datasets in our notes:** *TotalSegmentator*, *Balgrist-V0*, *SPIDER*, and *HPSP / PACS-to-Morphometrics* appear in comparative and project notes separately from the core MedSAM2 annotated datasets above.

---

## How Training Works (From Current Notes)

- **Architecture and adaptation:** MedSAM2 builds on SAM2 (Hiera vision backbone, memory attention, and `3 x 512 x 512` input sizing) and adapts it via full fine-tuning on medical 3D pairs and video frames.
- **Iterative Human-in-the-Loop (HITL) fine-tuning:** Across multi-round annotation workflows, once dozens of new annotations are completed, MedSAM2 is fine-tuned for **6 to 15 epochs** to update the model for the next annotation round (cutting average annotation time per case by >85% across CT, MRI, and ultrasound video).
- **What is not yet in our notes:** Exact train/validation/test splits, learning rates, batch sizes, and full training hyperparameters for each dataset are not specified in our current notebook snippets and can be checked in the repository's `.yaml` configs and training scripts when needed.
