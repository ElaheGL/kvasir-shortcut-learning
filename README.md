# Shortcut Learning Behind High Accuracy on Kvasir

Code for the paper:

> E. Goli, B. Anber, M. Şah. *Shortcut Learning Behind High Accuracy on Kvasir: Identifying, Mitigating, and Quantifying Acquisition Cues in Gastrointestinal Endoscopy Classification.* Submitted to *Pattern Analysis and Applications*.

The repository contains the four stages of the framework: leakage-aware grouping and splitting, shortcut identification, shortcut-aware preprocessing, and shortcut quantification (acquisition-device probe and counterfactual tests), together with the training code for the five classifiers.

## Dataset

The experiments use the classification subset of **Kvasir v1** (4,000 images, 8 classes), released by Pogorelov et al. (2017). The images are not included in this repository. Download them from Kaggle:
https://www.kaggle.com/datasets/abdallahwagih/kvasir-dataset-for-classification-and-segmentation

## Repository structure

```
kvasir_shortcut_learning.ipynb   # all stages of the framework (Kaggle notebook)
requirements.txt
LICENSE
```

## Requirements

Python 3, PyTorch, timm, OpenCV, scikit-learn, SciPy, NumPy, pandas. The packages are listed in `requirements.txt`.

## How to run

1. Download Kvasir v1 (or attach it as a Kaggle input) and set the dataset path at the top of the notebook.
2. Run the cells of `kvasir_shortcut_learning.ipynb` in order (a GPU is needed for the training cells). The notebook reproduces the near-duplicate groups and the data split (seed 42) and fits the overlay mask from the training images only.
3. Random seeds used in the paper: 0, 42, 5, 7, 9 and 12 (split seed: 42).

## Citation

If you use this code, please cite the paper (citation details will be added after publication).

## License

MIT License
