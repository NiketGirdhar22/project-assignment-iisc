# VisDrone Object Detection + Tracking Assignment

This repository contains a two-stage tracking-by-detection pipeline:
- Stage 1: Detector training (`Faster R-CNN`)
- Stage 2: Tracking (`ByteTrack`) + MOT evaluation

## Project Files

- `stage1_detection_training.ipynb`: detector training and validation
- `stage2_tracking_pipeline.ipynb`: tracking pipeline and evaluation
- `submission_final.ipynb`: final consolidated report notebook
- `assignment_methodology_summary.md`: methodology summary (export to PDF for submission)
- `FORM_ANSWERS.md`: form-ready answers extracted from notebooks
- `weights/`: trained checkpoints
- `outputs/`: metrics and qualitative outputs
- `images/`: screenshots/figures for docs

## 1. Environment Setup

1. Create and activate a Python virtual environment.
2. Open notebooks in Jupyter or Colab.
3. Run each notebook's install cells.

The notebooks already include `%pip` cells for dependencies such as:
- `torch`, `torchvision`, `pycocotools`, `opencv-python`, `matplotlib`, `tqdm`, `pandas`
- `motmetrics`, `supervision`, `lap`, `cython_bbox`
- `TrackEval` via Git install

## 2. Dataset Layout (Required)

Keep the following folders in project root:
- `./VisDrone2019-DET-train`
- `./VisDrone2019-DET-val`
- `./VisDrone2019-MOT-val`

## 3. Reproduce Results

Run notebooks in this order:
1. `stage1_detection_training.ipynb`
2. `stage2_tracking_pipeline.ipynb`
3. `submission_final.ipynb`

Expected key artifacts:
- Detector weights: `weights/best_detector.pth`
- Stage-2 weights: `weights/stage2_best_weights.pth`
- Detection metrics: `outputs/detection_metrics.json`
- Tracking metrics: `outputs/tracking_metrics.json`
- Final table: `outputs/final_results_table.csv`

## 4. Convert Methodology to PDF

Use either of these options:
- VS Code Markdown export
- `pandoc assignment_methodology_summary.md -o assignment_methodology_summary.pdf`

## 5. Push Weights to GitHub (with Git LFS)

The `.pth` files are larger than GitHub's normal file-size limit. Use LFS:

```bash
git init
git lfs install
git lfs track "weights/*.pth"
git add .gitattributes
git add .
git commit -m "Add assignment notebooks, docs, outputs, and weights"
git branch -M main
git remote add origin <YOUR_GITHUB_REPO_URL>
git push -u origin main
```

If the remote already exists, skip `git remote add origin ...`.

## 6. Images Folder

Use `images/` for screenshots and qualitative result visuals used in your documentation and submission.
