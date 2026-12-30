# Credits and licenses

This dataset combines images from seven public sources. Each image stays under the license of its source. `image_sources.csv` gives the source, original file and license of every image. No single license covers the whole collection.

| Source | People | Images | License | Link |
|---|---|---|---|---|
| Brain tumor dataset, Jun Cheng (Figshare), China | 207 | 3,064 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | https://doi.org/10.6084/m9.figshare.1512427 |
| Pituitary neuroendocrine tumor MRI dataset, Pandit et al., UK | 131 | 1,749 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | https://doi.org/10.6084/m9.figshare.27894084 |
| Gazi Brains 2020, Turkey | 100 | 1,598 | [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0) | https://www.kaggle.com/datasets/gazibrains2020/gazi-brains-2020 |
| Supratentorial meningioma set, Hwang et al., Seoul, South Korea | 101 | 1,120 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | https://doi.org/10.5281/zenodo.5945963 |
| IXI dataset, London, UK | 126 | 1,004 | [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/) | https://brain-development.org/ixi-dataset/ |
| BTC_preop (OpenNeuro ds001226), Aerts and Marinazzo, Ghent, Belgium | 36 | 462 | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) | https://openneuro.org/datasets/ds001226 |
| ReMIND, Juvekar et al., The Cancer Imaging Archive, Boston, USA | 41 | 303 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | https://doi.org/10.7937/3RAG-D070 |

**Changes made to the originals:** 2D slices were selected from the scans, turned to a common orientation, cropped to the head, scaled in brightness, resized to 256 x 256 pixels, saved as PNG and renamed. Tumor boxes were derived from the tumor outlines of the sources. The images were divided over 10 simulated hospitals.

**IXI images** (`license` = CC BY-SA 3.0) are changed versions of the originals and are shared under CC BY-SA 3.0.

The original authors did not review or endorse this collection.

## Please cite

- Cheng J, et al. Enhanced Performance of Brain Tumor Classification via Tumor Region Augmentation and Partition. PLOS ONE, 2015. https://doi.org/10.1371/journal.pone.0140381
- Pandit A, et al. Mapping Pituitary Neuroendocrine Tumors: An Annotated MRI Dataset Profiling Tumor and Carotid Characteristics. Scientific Data, 2025. https://doi.org/10.1038/s41597-024-04218-8
- Hwang K, et al. Fully Automated Segmentation Models of Supratentorial Meningiomas Assisted by Inclusion of Normal Brain Images. Journal of Imaging, 2022. https://doi.org/10.3390/jimaging8120327
- Aerts H, et al. Modeling Brain Dynamics in Brain Tumor Patients Using the Virtual Brain. eNeuro, 2018. https://doi.org/10.1523/ENEURO.0083-18.2018
- Juvekar P, et al. The Brain Resection Multimodal Imaging Database (ReMIND). The Cancer Imaging Archive, 2023. https://doi.org/10.7937/3RAG-D070
- Gazi Brains 2020 and IXI: name the dataset and its link above.

For research only, not for diagnosis.
