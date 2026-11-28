<p align="center"><img src="docs/assets/banner.png" alt="Shogi Piece Detection: Recognize shogi pieces from broadcast video frames with AI" width="880"></p>

<p align="center"><strong>Recognize shogi pieces from broadcast video frames with AI</strong></p>

<p align="center"><a href="https://github.com/conao3/shogi-detect.py/stargazers"><img src="https://img.shields.io/github/stars/conao3/shogi-detect.py?style=flat" alt="GitHub stars"></a></p>

<p align="center"><a href="#overview">Overview</a> | <a href="#methodology">Methodology</a> | <a href="#key-findings">Key Findings</a> | <a href="#resources">Resources</a> | <a href="#license">License</a></p>

<h1>Shogi Piece Detection</h1>

A machine learning project for recognizing shogi (Japanese chess) pieces from broadcast images using Microsoft Azure Custom Vision.

## Overview

This project explores image classification to identify shogi pieces from video frames captured during NHK Cup shogi broadcasts. Using Custom Vision's transfer learning capabilities, the classifier achieves solid recognition performance across 28 piece classes.

**Results**: Precision 92.7%, Recall 90.0%

## Background

Previous attempts at shogi piece classification using machine learning showed limited success due to significant differences between training images (clean, isolated pieces) and test images (actual game footage). This project addresses that gap by training directly on broadcast video frames, ensuring consistency between training and inference conditions.

## Methodology

### Data Collection

1. Captured approximately 200 board screenshots from NHK Cup broadcast recordings
2. Applied classical image processing in Python to detect and extract the board region
3. Sliced each board into a 9x9 grid, yielding around 16,000 cell images
4. Manually classified cells into piece vs. empty using a custom PHP web application
5. Labeled approximately 5,000 piece images across 28 classes
6. Augmented underrepresented classes with random noise transformations

### Training

- Platform: Microsoft Azure Custom Vision
- Training images: 100 per class
- Image size: 33x33 pixels (normalized)

## Project Structure

```
shogi-detect.py/
├── preprocess/
│   ├── split_images.py        # Board region detection and grid slicing
│   ├── split_manual_images.py # Manual image processing utilities
│   ├── flip_images.py         # Image augmentation
│   ├── classify_pieces.php    # Web UI for manual classification
│   └── index.php              # Classification app entry point
├── imgs/                      # Documentation images
├── README.org                 # Original Japanese report (Org-mode)
├── README.tex                 # LaTeX version of the report
└── report.pdf                 # Compiled report
```

## Key Findings

- Pieces with distinctive shapes (Knight, Pawn) achieved higher recognition rates
- Visually similar pieces (Lance vs. Pawn) showed more confusion
- Classes with limited training data (Promoted Knight had only 10 original samples) performed worse despite augmentation
- Higher resolution images (100x100 pixels) may improve accuracy for similar-looking pieces

## Requirements

- Python 3.x
- PHP (for the classification web app)
- Microsoft Azure account (for Custom Vision)

## Resources

- [Custom Vision Project](https://www.customvision.ai/projects/135388ba-c306-4ab4-b68d-9bfdcf671a0d#/performance) - Model performance dashboard
- [Raw Image Data](http://apps.conao3.com/files/images-raw.tar.gz) - Original piece images used for training

## References

- [sugyan's Shogi Piece Classifier](https://memo.sugyan.com/entry/2018/05/02/182830) - Prior work on shogi piece classification
- [TensorFlow Idol Face Recognition](https://qiita.com/sugyan/items/f89cba95d67ab297d306) - Related image classification project
- [Microsoft Azure Custom Vision](https://www.customvision.ai) - Training platform

## License

This project was created as part of an Intelligent Systems course (2018).

## Author

Naoya Yamashita (conao3)
