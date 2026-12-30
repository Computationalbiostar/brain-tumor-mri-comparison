<div align="center">

# 🧠 Brain Tumour MRI: Five Models Compared

**58% of a popular dataset's test images had a near-duplicate in training. This project fixes the split, then compares the models fairly.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![timm](https://img.shields.io/badge/Models-timm-6A1B9A)
![Kaggle](https://img.shields.io/badge/Run_on-Kaggle-20BEFF?logo=kaggle&logoColor=white)


[Main findings](#main-findings) · [The duplicate problem](#the-duplicate-problem) · [How it was done](#how-it-was-done) · [Results](#results) · [Limits](#limits) · [Run it](#run-it)

</div>

Five deep learning models sort brain MRI images into glioma, meningioma, pituitary tumour and no tumour. Many projects report very high accuracy on this dataset. This one checks the data first, removes the duplicates, and then trains every model in the same way.

![Macro-F1 of five models with 95% intervals](results/five_model_comparison.png)

> **Research and learning project.** Not a medical device, and not medical advice.

## Main findings

| | Finding |
|---|---|
| 🔍 | **845 of 1,468 official test images (58%) had a near-duplicate in the training folder.** A model tested that way can score well by recognising images it has already seen |
| 🎯 | **EfficientNet-B0 got 977 of 1,000 test images right** on the new split. It was selected because it did best on validation data |
| 🤝 | **There is no clear winner.** The top three models scored 97.7% to 98.4%, and their intervals overlap |
| 🚀 | **Pretraining matters.** A small network trained from scratch reached only 86.0% |

## The duplicate problem

![Five pairs of near-duplicate images](results/near_duplicates.png)

*Each column is one pair found in the dataset. Some are mirrored, and others differ only in contrast.*

1. **Exact copies:** 322 of 7,200 images were removed.
2. **Near-duplicates:** each image became a 256-bit difference hash. Images differing in at most 10 bits were grouped, and mirrored versions were checked too. This found 7,138 pairs.
3. **New split:** every group stays on one side, so a near-duplicate can't be in both training and test.

## How it was done

| Step | Details |
|---|---|
| Data | [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset), 7,200 images in four classes |
| Split | 4,829 training, 1,049 validation and 1,000 test images |
| Models | Small CNN, ResNet-50, EfficientNet-B0, ConvNeXt-Tiny, ViT-Small |
| Training | Same data, optimiser and schedule for all. Up to 12 epochs, stopping early on validation macro-F1 |
| Testing | Once per model, with 95% intervals from resampling whole duplicate groups |
| Explanation | Grad-CAM heatmaps for the selected model |

## Results

| Model | Accuracy | Macro-F1 (95% interval) | Parameters | Training time |
|---|---|---|---|---|
| ConvNeXt-Tiny | 98.4% | 0.984 (0.975 to 0.992) | 27.8 M | 7.4 min |
| ViT-Small | 97.9% | 0.979 (0.968 to 0.989) | 21.7 M | 3.9 min |
| **EfficientNet-B0 (selected)** | 97.7% | 0.977 (0.966 to 0.986) | **4.0 M** | 5.0 min |
| ResNet-50 | 96.6% | 0.966 (0.953 to 0.978) | 23.5 M | 6.3 min |
| Small CNN, from scratch | 86.0% | 0.861 (0.832 to 0.885) | 0.4 M | 3.0 min |

**Why not ConvNeXt-Tiny?** Choosing a model by its test score would make that score unfair. EfficientNet-B0 had the best validation score and is about seven times smaller.

### Where the selected model went wrong

<img src="results/confusion_matrix.png" width="420" alt="Confusion matrix for EfficientNet-B0">

It made 23 mistakes in 1,000 images:

- **14** mixed up glioma and meningioma.
- **4** called a tumour "no tumour", the most serious kind of error.
- **3** called an image without a tumour a tumour.
- **2** were other mix-ups between tumour types.

### Where it looked

![Grad-CAM heatmaps for twelve test images](results/gradcam.png)

The heatmap sits on the tumour in several meningioma images, but it is spread out or misses the tumour in some glioma and pituitary images. High accuracy alone doesn't show that a model uses the right evidence.

## Limits

- **The same patient may still be in training and test.** The dataset has no patient IDs. A [published audit](https://arxiv.org/abs/2610.00421) found this for 95.5% of the official test images it could trace.
- **"No tumour" images come from a different source** than the tumour images, so a model could learn the source instead of the disease. Scored on the three tumour types alone, EfficientNet-B0 reached a macro-F1 of 0.979.
- The duplicate cut-off of 10 bits is a judgement, checked by looking at example pairs.
- One split and one random seed were used, and no data from another hospital was tested.

## What came next

These limits led to **[NeuroChat](https://github.com/Computationalbiostar/neurochat)**. It uses scans with patient IDs and expert outlines, splits them by patient, and adds a chatbot that answers from published papers.

## Run it

1. Import `Brain_Tumour_MRI_Comparison.ipynb` into Kaggle.
2. Add the dataset `masoudnickparvar/brain-tumor-mri-dataset`.
3. Turn on a **GPU** and **Internet**, then run all cells. It took about 30 minutes.

## Files

| File | Contents |
|---|---|
| `Brain_Tumour_MRI_Comparison.ipynb` | The full run, with results. Warnings and progress bars were removed for easier reading |
| `results/results.csv` | Scores for all five models |
| `results/` | Charts and example images |

## License

Copyright (c) 2026 Computationalbiostar. The code is released under the [MIT License](LICENSE). The MRI images shown in the notebook and in `results/` are not covered by it: they keep the licence of the [original dataset](https://www.kaggle.com/datasets/masoudnickparvar/brain-tumor-mri-dataset).
