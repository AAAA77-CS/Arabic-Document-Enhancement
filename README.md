# Arabic Document Image Enhancement

## Project Title
Enhancement of Degraded Printed Arabic Document Images
for Improved Text Recognition

## Objective
Improve Arabic OCR performance by applying traditional
image processing techniques to degraded printed documents.

## Dataset
SDADDS-Guelma - Printed Subset
https://zenodo.org/records/10896124

## Tools
- Python
- Google Colab
- OpenCV
- NumPy
- Pandas
- Tesseract OCR (Arabic)
- Matplotlib
- jiwer

## Preprocessing Methods
1. Median Filtering (3x3)
2. Otsu Thresholding
3. Morphological Background Correction
4. Hough-based Deskewing

## Evaluation
- 45 degraded document images
- 33 unique source documents
- 9 degradation categories
- 5 rotated images evaluated separately

## Metrics
- Character Error Rate (CER)
- Word Error Rate (WER)

## Main Results

45-image evaluation:

| Method | CER | WER |
|---|---|---|
| Degraded | 0.5614 | 1.2404 |
| Median + Otsu | 0.5020 | 1.1963 |
| Background Correction | 0.3447 | 0.9016 |

Rotation subset:

| Method | CER | WER |
|---|---|---|
| Degraded | 0.3469 | 0.8974 |
| Deskewing Only | 0.2921 | 0.7654 |

## Main Finding
Morphological Background Correction achieved the best
overall OCR performance among the three methods tested
on the 45-image evaluation subset.

Hough-based Deskewing achieved the best average OCR
performance among the four compared methods on the
five rotated images.

## Limitations
The evaluation used a limited subset of synthetically
degraded documents. Results may not generalize to
naturally degraded documents.

## Project Files
- Colab notebook (.ipynb), saved separately
- Results/ : CSV tables and PNG figures
- requirements.txt : Python environment
- tesseract_version.txt : OCR engine version

## Reproducibility Note
The dataset archive is not included in the backup.
The notebook requires the SDADDS-Guelma printed subset,
Arabic Tesseract language data, and the original
preprocessing functions to reproduce the experiments.
