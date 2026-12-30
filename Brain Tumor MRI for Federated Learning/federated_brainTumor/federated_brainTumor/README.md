# Ten simulated hospitals

Each hospital trains on its own images at its own site and shares only its model with the central unit.

**Every patient belongs to exactly one hospital, and all images of a patient are either in training or in test.** No patient is shared between hospitals or between training and test (checked on the finished folders).

- Folders: `hospital_01` to `hospital_10`, each with `train/<class>/` and `test/<class>/`
- File names: `<class>_<number>.png`, the same names as in `../brain_tumor_merged`
- `splits.csv`: hospital, split, neutral patient code (P001 to P742), scan type, plane, skull (yes/no) and tumor box of every image
- `image_sources.csv`: source, original file and license of every image
- `CREDITS.md`: sources, licenses and publications to cite

## Number of images

| Hospital | Split | Glioma | Meningioma | Pituitary | No tumor | Total |
|---|---|---|---|---|---|---|
| hospital_01 | train | 216 | 146 | 162 | 219 | 743 |
| hospital_01 | test | 53 | 36 | 40 | 53 | 182 |
| hospital_02 | train | 216 | 146 | 161 | 220 | 743 |
| hospital_02 | test | 53 | 36 | 45 | 53 | 187 |
| hospital_03 | train | 216 | 146 | 162 | 222 | 746 |
| hospital_03 | test | 54 | 37 | 40 | 66 | 197 |
| hospital_04 | train | 217 | 146 | 162 | 222 | 747 |
| hospital_04 | test | 53 | 36 | 41 | 53 | 183 |
| hospital_05 | train | 215 | 146 | 160 | 221 | 742 |
| hospital_05 | test | 56 | 35 | 40 | 54 | 185 |
| hospital_06 | train | 216 | 146 | 161 | 223 | 746 |
| hospital_06 | test | 54 | 36 | 40 | 52 | 182 |
| hospital_07 | train | 218 | 146 | 162 | 219 | 745 |
| hospital_07 | test | 54 | 36 | 40 | 54 | 184 |
| hospital_08 | train | 216 | 146 | 160 | 219 | 741 |
| hospital_08 | test | 54 | 36 | 40 | 52 | 182 |
| hospital_09 | train | 215 | 146 | 162 | 221 | 744 |
| hospital_09 | test | 54 | 36 | 42 | 53 | 185 |
| hospital_10 | train | 215 | 146 | 162 | 220 | 743 |
| hospital_10 | test | 53 | 36 | 40 | 64 | 193 |
| **all** | train | 2160 | 1460 | 1614 | 2206 | 7440 |
| **all** | test | 538 | 360 | 408 | 554 | 1860 |

## Number of patients

Pituitary patients also provide tumor-free slices, so they can count in two classes; the total counts each person once.

| Hospital | Split | Glioma | Meningioma | Pituitary | No tumor | Total |
|---|---|---|---|---|---|---|
| hospital_01 | train | 13 | 15 | 15 | 25 | 58 |
| hospital_01 | test | 3 | 4 | 4 | 6 | 15 |
| hospital_02 | train | 13 | 15 | 15 | 28 | 59 |
| hospital_02 | test | 3 | 4 | 4 | 6 | 15 |
| hospital_03 | train | 14 | 15 | 15 | 28 | 60 |
| hospital_03 | test | 3 | 4 | 4 | 8 | 16 |
| hospital_04 | train | 14 | 15 | 15 | 24 | 60 |
| hospital_04 | test | 3 | 4 | 4 | 6 | 15 |
| hospital_05 | train | 14 | 14 | 16 | 29 | 60 |
| hospital_05 | test | 3 | 4 | 4 | 5 | 14 |
| hospital_06 | train | 14 | 15 | 15 | 28 | 60 |
| hospital_06 | test | 3 | 4 | 4 | 7 | 15 |
| hospital_07 | train | 14 | 15 | 15 | 28 | 60 |
| hospital_07 | test | 3 | 4 | 4 | 5 | 15 |
| hospital_08 | train | 13 | 14 | 16 | 28 | 59 |
| hospital_08 | test | 3 | 4 | 4 | 7 | 15 |
| hospital_09 | train | 13 | 14 | 15 | 26 | 58 |
| hospital_09 | test | 3 | 4 | 4 | 5 | 15 |
| hospital_10 | train | 14 | 13 | 15 | 25 | 57 |
| hospital_10 | test | 3 | 4 | 4 | 6 | 16 |
| **all** | train | 136 | 145 | 152 | 269 | 591 |
| **all** | test | 30 | 40 | 40 | 61 | 151 |

## Scans without skull

1,120 images (952 meningioma, 168 no tumor; 101 people) come from scans in which the skull was removed. They are marked `skull = no` in `splits.csv`. No glioma or pituitary image is of this kind, so a model can learn "no skull = meningioma". **Report meningioma results separately for `skull = yes` and `skull = no`.** Every hospital tests on 2 meningioma patients of each kind.
