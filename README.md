# SonoDAPT · Few-shot object detection in forward-looking sonar

Benchmark data for **SonoDAPT: Branch-Specific Gradient Scaling for Base-Class Retention in Few-Shot Sonar Object Detection**.

This release contains the partitions, exact support choices, random seeds, evaluation protocol and results. The SonoDAPT implementation will be released in [this repository](https://github.com/wildboy1111/SonoDAPT) upon acceptance. The reserved [src/](src/) directory contains no implementation.

## Start here

1. Obtain the original images and bounding-box annotations from the dataset providers listed below. Retain the original file names and XML object order.
2. Choose a dataset and a paper split in [classes.csv](splits/classes.csv). Each split has seven base and three novel categories.
3. Use [the support index](support/index.csv) to select a shot count and support draw. Each CSV identifies the exact **instances** for one run. The same support choices apply to both UATD tests.
4. Follow the [evaluation protocol](protocol/evaluation.md) and compare against the [per-draw results](results/per_draw.csv), [four-draw summaries](results/by_setting.csv) and [macro results](results/macro.csv). See the [data dictionary](protocol/files.md) for row keys and units.

| Dataset | Split | Novel classes | Training images | Test images |
|---|---:|---|---:|---:|
| UATD | 1 | circle cage, cylinder, ROV | 7,600 | 800 + 800 |
| UATD | 2 | ball, plane, square cage | 7,600 | 800 + 800 |
| UATD | 3 | cube, human body, tyre | 7,600 | 800 + 800 |
| Marine Debris (DEBRIS) | 1 | Propeller, Standing-bottle, Hook | 1,457 | 411 |

The benchmark covers 1, 3, 5, 10 and 30 shots, with four support draws per setting. The 80 support manifests contain 7,840 instance selections across draws and shot counts. Eight detectors contribute 1,120 test evaluations across 280 method–split–shot–test settings.

### Worked example

[UATD split 1, 1 shot, draw 1](support/uatd/split1/1shot/draw1.csv) selects a ball in training image **00760.bmp**. The first XML object is the selected ball. The square cage in the same image is a separate object. Selecting the whole image would change the benchmark. Use the three rows marked novel for novel-only adaptation and all ten rows for joint adaptation.

### Reference results

| Test | TFA nAP50 | SonoDAPT nAP50 | Gain (points) |
|---|---:|---:|---:|
| UATD test1 | 43.54 | 48.08 | +4.54 |
| UATD test2 | 42.75 | 47.90 | +5.15 |
| DEBRIS test | 48.99 | 60.64 | +11.65 |

Values are macro means over split and shot settings. Gains use unrounded values. The complete result files include all methods, all four draws and all nine AP metrics.

## Original datasets and attribution

- **UATD** — [Data on Figshare](https://doi.org/10.6084/m9.figshare.21331143.v3) and [Xie, Yang and Qiu, Scientific Data, 2022](https://doi.org/10.1038/s41597-022-01854-w).
- **Marine Debris** — [Original dataset repository](https://github.com/mvaldenegro/marine-debris-fls-datasets), water-tank segmentation subset. See [Singh and Valdenegro-Toro, ICCV Workshops, 2021](https://doi.org/10.1109/ICCVW54120.2021.00417) and [Valdenegro-Toro et al., OCEANS, 2025](https://doi.org/10.1109/OCEANS58557.2025.11104623). The class partition and train/test proportions follow [Zhou et al., 2026](https://doi.org/10.1109/JOE.2026.3659748). The image lists here specify our own draw.

Please credit the original dataset creators and follow their respective terms of use. This package contains benchmark metadata and numerical results. It does not redistribute source images, XML files, segmentation masks or model weights.

## Integrity

The CSV files use UTF-8 and a header row. Preserve leading zeros in file names. From the repository root, run `sha256sum -c SHA256SUMS` to check the release on Linux. No GPU or machine learning framework is needed to inspect the benchmark.
