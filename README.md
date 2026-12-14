# Pediatric Forearm Fracture Classification

A team coursework project that compares three deep learning models for classifying pediatric forearm X-rays by fracture location: **distal**, **midshaft**, or **proximal**. The notebook compares a CNN trained from scratch with two pretrained models, VGG16 and ResNet-18.

## Results

Saved notebook results on the **2,106-image PediURF test split**, rounded to whole percentages. Precision and F1 are weighted by class support.

| Model | Accuracy | Weighted precision | Weighted F1 |
| --- | ---: | ---: | ---: |
| Custom CNN | 68% | 72% | 70% |
| VGG16 | 75% | 78% | 76% |
| ResNet-18 | 90% | 91% | 90% |

ResNet-18 scored highest on this split. The notebook also includes per-class metrics and confusion matrices. These are coursework results, not clinical validation.

## Files

- [DS_Project_.ipynb](DS_Project_.ipynb): preprocessing, training, evaluation, and visualizations.
- [Pediatric-Bone-Fracture-Classification.pdf](Pediatric-Bone-Fracture-Classification.pdf): project report.

## Run the notebook

1. Open the notebook in Google Colab with a GPU runtime. It uses PyTorch, torchvision, NumPy, pandas, Pillow, Matplotlib, seaborn, and scikit-learn.
2. Download the [PediURF dataset from Figshare](https://doi.org/10.6084/m9.figshare.29998954) and extract it separately. The dataset is not bundled with this repository.
3. Put the extracted dataset at `data/PediURF` or set `PEDIURF_DATA_DIR` to its path. In Colab, mount Google Drive first if the dataset is stored there. The dataset folder should contain `train/` and `test/`, each with fracture-class folders and image subfolders.
4. Run the notebook in order. The pretrained models may download weights on the first run.

Sample X-rays are omitted from the public report and notebook. The results charts and confusion matrices are retained. Training was not rerun for this release.

## Dataset credit

This project uses the **Pediatric Ulna and Radius Fractures (PediURF)** dataset. Please cite the dataset and its accompanying paper:

- **Dataset:** Tang, S., et al. (2025). *A Comprehensive X-ray Dataset for Pediatric Ulna and Radius Fractures Analysis* [Data set]. Figshare. [doi:10.6084/m9.figshare.29998954](https://doi.org/10.6084/m9.figshare.29998954)
- **Data descriptor:** Tang, S., et al. (2026). A Comprehensive X-ray Dataset for Pediatric Ulna and Radius Fractures Analysis. *Scientific Data, 13*, 308. [doi:10.1038/s41597-026-06666-w](https://doi.org/10.1038/s41597-026-06666-w)

The full dataset is downloaded separately. Check the dataset's own license before redistributing any sample X-rays.

## Related research

- Ju, R.-Y., & Cai, W. (2023). Fracture detection in pediatric wrist trauma X-ray images using YOLOv8 algorithm. *Scientific Reports, 13*, 20077. [doi:10.1038/s41598-023-47460-7](https://doi.org/10.1038/s41598-023-47460-7). This paper uses a different dataset.
