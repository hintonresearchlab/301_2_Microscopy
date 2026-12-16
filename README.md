# Rethinking Classical Priors in Deep Microscopy Super-Resolution

### A Hypothesis-Driven Analysis

[![ICVGIP 2026](https://img.shields.io/badge/ICVGIP_2026-Accepted-brightgreen)](https://icvgip.in/2026/#paper-306)
![Task](https://img.shields.io/badge/Task-Microscopy%20Super--Resolution-teal)
[![arXiv](https://img.shields.io/badge/arXiv-Preprint-b31b1b.svg)](https://arxiv.org/2612.23905)
[![PyTorch](https://img.shields.io/badge/PyTorch-Deep%20Learning-EE4C2C.svg?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB.svg?logo=python&logoColor=white)](https://www.python.org/)
[![Dataset](https://img.shields.io/badge/Dataset-SR--CACO--2-purple.svg)]([https://github.com](https://github.com/sbelharbi/sr-caco-2)/)
[![Code](https://img.shields.io/badge/Code-GitHub-black.svg?logo=github)](https://github.com/hintonresearchlab/rethinking-classical-priors-microscopy-sr)

**Authors:** [Debasish Dutta](https://orcid.org/0000-0003-0315-3873) ·
[Deepjyoti Chetia](https://orcid.org/0009-0004-7632-3700) ·
[Sanjib Kr. Kalita](https://orcid.org/0000-0002-0576-3010)

**Affiliation:** [Department of Computer Science Gauhati University](https://gauhati.ac.in/departments/computer-science/)

**Research Lab:** [Hinton Research Lab](https://hintonresearchlab.github.io/)

---

## Overview

Do classical image-restoration priors always improve deep-learning-based microscopy super-resolution?

This repository accompanies our hypothesis-driven investigation of the effectiveness of classical image restoration techniques when integrated into deep learning-based super-resolution (SR) frameworks.

We systematically evaluate whether traditional deconvolution and denoising techniques enhance reconstruction quality or introduce limitations when combined with neural SR architectures.

![methodo pipeline](pipeline_arch.drawio.png)

The experimental analysis focuses on two representative deep SR architectures:

- **SRCNN:** Pre-upsampling convolutional neural network.
- **EDSR:** Deep residual network employing post-upsampling.

Experiments are conducted on the **SR-CACO-2 confocal fluorescence microscopy dataset** at ×2 and ×4 upsampling factors.

The objective is not to develop a new state-of-the-art SR architecture but to investigate the conditions under which classical restoration priors improve or degrade learned reconstruction.

## Research Objectives

This study investigates the following questions:

1. Do classical restoration priors consistently improve deep microscopy SR performance?
2. How do fixed preprocessing and learnable prior integration differ?
3. Does the effectiveness of a classical prior depend on the underlying neural architecture?
4. Under what experimental configurations can classical restoration methods reduce reconstruction quality?

## Methodology

Three experimental configurations are investigated.

### 1. Deep SR Baselines

Two neural architectures are evaluated without additional classical restoration.

**SRCNN:** Uses bicubic interpolation before CNN-based reconstruction.

**EDSR:** Uses deep residual feature extraction followed by learned upsampling.

### 2. Fixed Classical Preprocessing

Classical restoration techniques are applied before the input is processed by the SR network.

The investigated approaches are:

- **Wiener Deconvolution:** Regularized inverse filtering.
- **Richardson–Lucy (RL):** Iterative deconvolution based on a Poisson noise model.
- **BM3D:** Non-local patch-based image denoising.

The restoration operators remain fixed during neural network training.

### 3. Learnable Classical Priors

Classical restoration operators are incorporated as differentiable modules within deep SR networks.

Two configurations are evaluated:

- Learnable Wiener deconvolution.
- Learnable Richardson–Lucy deconvolution.

These modules allow restoration parameters to be optimized jointly with the neural network.

## Dataset

**SR-CACO-2: A Dataset for Confocal Fluorescence Microscopy Image Super-Resolution**

The dataset provides paired low-resolution and high-resolution confocal fluorescence microscopy images.

**Experimental settings:**

| Parameter | Configuration |
|---|---|
| Dataset | SR-CACO-2 |
| Imaging modality | Confocal fluorescence |
| Upsampling factors | ×2 and ×4 |
| SR architectures | SRCNN, EDSR |
| Fixed restoration methods | Wiener, RL, BM3D |
| Learnable restoration modules | Wiener, RL |
| Evaluation metrics | PSNR, SSIM |

The dataset is not redistributed in this repository. Users should obtain it from the original dataset maintainers.

## Experimental Results

### Baseline Performance

| Model | PSNR ×2 | SSIM ×2 | PSNR ×4 | SSIM ×4 |
|---|---:|---:|---:|---:|
| SRCNN | 32.2483 | 0.8851 | 32.5729 | 0.8862 |
| EDSR | 32.2636 | 0.8847 | 32.1330 | 0.8647 |

### Fixed Classical Preprocessing

The following results represent changes in PSNR and SSIM relative to the corresponding baseline.

| Model | Prior | ×2 ΔPSNR / ΔSSIM | ×4 ΔPSNR / ΔSSIM |
|---|---|---|---|
| SRCNN | Wiener | +0.1968 / −0.0022 | +0.0366 / 0.0000 |
| SRCNN | RL | +0.2725 / +0.0013 | +0.0713 / −0.0013 |
| SRCNN | BM3D | +0.2599 / +0.0026 | −0.4807 / −0.0086 |
| EDSR | Wiener | +0.0608 / +0.0043 | +0.1420 / +0.0117 |
| EDSR | RL | +0.0161 / +0.0132 | +0.0075 / +0.0103 |
| EDSR | BM3D | −0.1128 / +0.0002 | −0.1607 / +0.0116 |

### Learnable Classical Priors

| Model | Prior | ×2 ΔPSNR / ΔSSIM | ×4 ΔPSNR / ΔSSIM |
|---|---|---|---|
| SRCNN | Wiener | +0.2557 / +0.0017 | +0.0974 / −0.0032 |
| SRCNN | RL | +0.2425 / +0.0005 | −0.4331 / −0.0101 |
| EDSR | Wiener | +0.1610 / +0.0132 | +0.2347 / +0.0200 |
| EDSR | RL | +0.0608 / +0.0043 | +0.2468 / +0.0228 |

*All PSNR changes are reported in dB. Positive values indicate improvements over the corresponding baseline.*

## Key Findings

### 1. Classical Priors Are Not Universally Beneficial

Classical restoration methods can improve reconstruction quality, but their effectiveness varies across experimental settings.

For example, BM3D preprocessing reduces SRCNN performance at ×4 by 0.4807 dB PSNR.

### 2. Architecture-Dependent Behavior

The same restoration method can produce contrasting outcomes depending on the SR architecture.

At ×4, learnable Richardson–Lucy integration:

- Improves EDSR by **+0.2468 dB PSNR**.
- Reduces SRCNN by **−0.4331 dB PSNR**.

This suggests that architectural compatibility plays an important role in prior integration.

### 3. Fixed Versus Learnable Prior Integration

Learnable restoration modules can provide improvements over fixed preprocessing in some configurations.

However, making a classical prior trainable does not guarantee improved reconstruction.

### 4. Metric-Dependent Behavior

Some configurations exhibit contrasting PSNR and SSIM trends.

For instance, EDSR with BM3D preprocessing at ×4 decreases PSNR while increasing SSIM.

This highlights the importance of interpreting reconstruction quality using complementary metrics.

## Reproducibility

This repository is intended to provide the implementations, configurations, and evaluation material associated with the study.

For complete reproducibility, the released code should specify:

- Training and testing dataset splits.
- Image preprocessing and normalization.
- SR architecture configurations.
- Classical restoration parameters.
- Training objectives and optimizer settings.
- Model checkpoints.
- Quantitative evaluation procedures.

The results presented above are those reported in the accepted manuscript. Executable reproduction instructions should be added once the corresponding scripts and configurations are organized and verified.

## Limitations

The study focuses on representative restoration techniques and two deep SR architectures using one confocal fluorescence microscopy dataset.

The reported results describe observed reconstruction performance differences. They do not establish statistical significance across independent training runs or generalization to other microscopy modalities.

Future investigations may consider additional architectures, datasets, and gradient-sensitive image-quality metrics.

## Citation

If you find this work useful, please cite:

```bibtex
@inproceedings{dutta2026rethinking,
  title = {Rethinking Classical Priors in Deep
           Microscopy Super-Resolution:
           A Hypothesis-Driven Analysis},
  author = {Dutta, Debasish and
            Chetia, Deepjyoti and
            Kalita, Sanjib Kr.},
  booktitle = {Indian Conference on Computer
               Vision, Graphics and
               Image Processing (ICVGIP)},
  year = {2026},
  note = {Accepted paper}
}
```

The citation will be updated with the official ACM proceedings metadata and DOI after publication.

## License

The repository's code license should be specified when the implementation is released.

The paper, microscopy dataset, and third-party materials may be governed by separate licenses.

## Acknowledgment

The authors acknowledge the University Grants Commission (UGC), India, for supporting the research through UGC-SRF.

## Contact

**Debasish Dutta**  
Department of Computer Science  
Gauhati University, Assam, India

Email: debasish@gauhati.ac.in
