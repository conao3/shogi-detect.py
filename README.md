<p align="center"><img src="docs/assets/banner.png" alt="shogi-detect.py: Recognize shogi pieces from broadcast video frames with AI" width="880"></p>
<p align="center"><strong>Recognize shogi pieces from broadcast video frames with AI</strong></p>
<p align="center"><a href="LICENSE"><img src="https://img.shields.io/github/license/conao3/shogi-detect.py" alt="License"></a> <a href="https://github.com/conao3/shogi-detect.py/stargazers"><img src="https://img.shields.io/github/stars/conao3/shogi-detect.py?style=flat" alt="GitHub stars"></a></p>
<p align="center"><a href="#overview">Overview</a> | <a href="#methodology">Methodology</a> | <a href="#key-findings">Key Findings</a> | <a href="#license">License</a></p>

## Overview

Extracting board states from shogi broadcast footage requires classifying 28 distinct piece states (14 piece types across both players, including promoted pieces) at low per-cell resolution. `shogi-detect.py` is a university course project that slices NHK Cup TV broadcast frames into 9x9 board cells, provides a browser-based labeling tool, and evaluates an Azure Custom Vision classifier. The original Japanese project report is preserved in [README.org](README.org) and [report.pdf](report.pdf).

## Methodology

The pipeline splits broadcast video frames into individual square crops and prepares training data for Azure Custom Vision:

1. Extract and slice 9x9 board regions into 33x33 pixel cell images with OpenCV scripts in `preprocess/`.
2. Label extracted cells using the lightweight PHP web UI (`index.php` and `classify_pieces.php`).
3. Augment opposing-player piece classes by rotating labeled images 180 degrees with `preprocess/flip_images.py`.
4. Train and evaluate a 28-class image classifier on Azure Custom Vision.

Run the preprocessing scripts from the `preprocess/` directory:

```bash
python3 preprocess/split_images.py
python3 preprocess/split_manual_images.py
python3 preprocess/flip_images.py
```

## Key Findings

From roughly 16,000 extracted board cells, around 5,000 images (33x33 px) were labeled across the 28 piece classes.

| Metric | Score |
| --- | --- |
| Precision | 92.7% |
| Recall | 90.0% |
| Labeled dataset size | ~5,000 images (33x33 px) |
| Extracted board cells | ~16,000 cells |
| Target classes | 28 shogi piece states |

### Repository Layout

- `preprocess/split_images.py`: automated OpenCV board detection and 9x9 cell cropping.
- `preprocess/split_manual_images.py`: manual coordinate cropping helper for frames where automated detection misses.
- `preprocess/flip_images.py`: 180-degree image rotation for data augmentation.
- `index.php`, `classify_pieces.php`: PHP labeling interface for sorting cropped cells into class directories.
- `README.org`, `report.pdf`: original Japanese report with full experimental charts and analysis.

## License

Licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.
