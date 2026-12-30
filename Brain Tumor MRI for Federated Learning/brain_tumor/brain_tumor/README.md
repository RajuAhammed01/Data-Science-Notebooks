# Merged brain tumor MRI dataset

9,300 MRI slices from 742 people, for sorting scans into **glioma, meningioma, pituitary tumor** or **no tumor** (adults).
Every image is a 256 x 256 grayscale PNG in `images/<class>/`, named `<class>_<number>.png` (for example `glioma_0001.png`). The numbers are in random order and say nothing about the source. `metadata.csv` describes each image; `image_sources.csv` lists where each one comes from, which the licenses require.

The same images, divided over 10 simulated hospitals with training and test folders, are in `../federated_hospitals`.

| Class | Images | People | Sources (images) |
|---|---|---|---|
| glioma | 2,698 | 166 | Figshare 1,426, Gazi 788, ReMIND 300, Ghent 184 |
| meningioma | 1,820 | 185 | Seoul 952, Figshare 708, Ghent 157, ReMIND 3 |
| pituitary | 2,022 | 192 | UK pituitary set 1,092, Figshare 930 |
| no_tumor | 2,760 | 199 without tumor + 131 pituitary patients | IXI 1,004, Gazi 810, UK pituitary set 657, Seoul 168, Ghent 121 |

## Notes for using it

- 657 `no_tumor` images are tumor-free slices of pituitary patients (see `label_basis`). They are there so that contrast agent alone does not give the tumor away.
- **1,120 images have no skull** (`skull = no`: 952 meningioma, 168 no_tumor, all from Seoul). Report meningioma results separately for images with and without skull; see the limits below.
- Report results per class, not only overall.
- For a new split, keep all images of a `patient_id` together (see `image_sources.csv`).

## Columns

- `metadata.csv`: `image`, `label`, `sequence` (T1, T1CE = T1 with contrast agent, T2, FLAIR), `plane`, `skull` (yes, or no if the source removed it), `tumor_x0..tumor_y1` (box around the tumor, in pixels)
- `image_sources.csv`: `image`, `patient_id`, `source`, `original_file`, `label_basis`, `diagnosis_detail`, `tumor_area_mm2` (blank for Figshare, which gives no pixel size), `license`, `source_url`

## Sources and licenses

| Source | People used | License | Link |
|---|---|---|---|
| Figshare brain tumor dataset (Cheng), China | 207 | CC BY 4.0 | https://doi.org/10.6084/m9.figshare.1512427 |
| Pituitary tumor MRI set | 131 | CC BY 4.0 | https://doi.org/10.6084/m9.figshare.27894084 |
| Gazi Brains 2020, Turkey | 100 | Apache 2.0 | https://www.kaggle.com/datasets/gazibrains2020/gazi-brains-2020 |
| BTC_preop (ds001226), Ghent, Belgium | 36 | CC0 | https://openneuro.org/datasets/ds001226 |
| ReMIND, Boston, USA | 41 | CC BY 4.0 | https://doi.org/10.7937/3RAG-D070 |
| Seoul meningioma set, South Korea | 101 | CC BY 4.0 | https://doi.org/10.5281/zenodo.5945963 |
| IXI, London, UK | 126 | CC BY-SA 3.0 | https://brain-development.org/ixi-dataset/ |

If you publish the data, name every source. Altered IXI images must be shared under the same license (ShareAlike).

## How the images were made

- Slices were taken from the 3D scans and turned to the usual radiology view, given square pixels, cropped to the head and scaled in brightness by one rule. Figshare slices got the same crop and scaling.
- Tumor slices were chosen with the tumor outlines that come with each source. Very small cross-sections were left out (under 20 mm2 with contrast, 50 mm2 without).
- Figshare numbers repeat exams separately (MR040240, MR040240B, ...). These were joined: its 233 patient numbers are about 207 people. Two further pairs that look alike were joined to be safe.
- The plane of Figshare images is not given by the source. It was read from matching BRISC images or predicted (98 % right in a test).
- Left out: pituitary patients 2, 80, 87 and 125 (outline does not fit the scan) and 46 (download incomplete); ReMIND patients with earlier surgery, or whose outline could not be matched to the scan; two ReMIND scans with noisy backgrounds.

## Checks

No identical images. Two image pairs from different patients have a similarity above 0.97; by eye they show different people. All files open and match the table.

## Known limits

- **Few meningioma patients per hospital.** Each of the 10 hospitals tests on 4 (2 with and 2 without skull), so results per hospital are rough. Also report results pooled over hospitals.
- **Missing skull gives meningioma away.** 85 % of the images without skull are meningioma, none are glioma or pituitary. A very simple model that saw only the outline of the head called 93 % of the skull-free meningioma test images correct, but also called 26 of the 28 skull-free test images without tumor meningioma. Adding these scans lowered its hit rate on meningioma images with skull from 54 % to 34 %. Removing the skull from all images would solve this.
- **Other shortcuts are reduced, not gone.** From the outline of the head alone that model reached 61 % mean accuracy over the four classes (guessing: 25 %); scan type alone gave 42 %. Pituitary tumors come only with contrast T1. High accuracy alone therefore does not prove that a model looks at the tumor. Compare its attention with the tumor boxes, and test on a source it has not seen.
- Diagnoses and outlines come from the sources. The merge was checked by eye on samples, not by a radiologist.
- For research only, not for diagnosis.

## Datasets that were checked and not used

| Dataset | Reason |
|---|---|
| Kaggle nickparvar v2, BRISC 2025, SARTAJ | 93 %, 94 % and 85 % of their tumor images are copies of Figshare images; the rest has no patient IDs. "No tumor" folders also hold CT scans and visible lesions |
| BDNeuro v9, PMRAM v2, multiclass 1200 | 82 to 84 % Figshare copies, some altered with noise or tilting; no patient IDs |
| Br35H | no license, no tumor type |
| Bangladesh 6056 | mostly known images, turned and tilted |
| Bahawalpur | labels not made by a radiologist |
| Jammu, Tlemcen | one class only / no matching tumor types |
| Kurdistan (Sulaymaniyah) | different "person" numbers show the same head |
| BraTS, FeTS, BraTS-MEN | need an account and approval |
