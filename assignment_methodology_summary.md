# Object Detection and Tracking Assignment: Methodology Summary

## 1. Objective

Build an end-to-end tracking-by-detection pipeline on VisDrone:
- Train/fine-tune an object detector (Stage 1)
- Run multi-object tracking using detections (Stage 2)
- Evaluate with detection and tracking metrics

## 2. Datasets Used

- `VisDrone2019-DET-train` for detector training
- `VisDrone2019-DET-val` for detector validation
- `VisDrone2019-MOT-val` for tracking and MOT evaluation

## 3. Model Choices

- Detector: `torchvision.models.detection.fasterrcnn_resnet50_fpn`
- Tracker: `ByteTrack` (via `supervision.ByteTrack`)
- ReID: Not used

Rationale:
- Faster R-CNN provides a strong and reliable baseline for small-object-heavy scenes.
- ByteTrack improves association by using high and low confidence detections and works well for online MOT.

## 4. Stage-1 Detection Pipeline

Pipeline steps:
1. Convert VisDrone DET annotations to COCO format.
2. Train/fine-tune Faster R-CNN on train split.
3. Validate on DET-val and save best checkpoint.
4. Export qualitative visualizations.

Key Stage-1 config:
- Batch size: `2`
- Epochs: `5`
- Learning rate: `0.005`
- Best checkpoint: `weights/best_detector.pth`

Stage-1 metrics (`outputs/detection_metrics.json`):
- Precision: `0.3085`
- Recall: `0.4017`
- mAP@0.50: `0.3595`
- mAP@0.50:0.95: `0.2091`
- mAR@0.50: `0.4780`
- mAR@0.50:0.95: `0.2987`

## 5. Stage-2 Tracking Pipeline

Pipeline steps:
1. Load Stage-1 detector weights.
2. (Optional) Adapt detector on MOT data and save Stage-2 checkpoint.
3. Run per-sequence detection + ByteTrack association.
4. Save MOT-format tracker outputs.
5. Evaluate using motmetrics and TrackEval.

Key Stage-2 config:
- Stage-2 adaptation epochs: `1`
- Stage-2 adaptation batch size: `2`
- Primary Stage-2 checkpoint: `weights/stage2_best_weights.pth`

Final tracking metrics (`outputs/tracking_metrics.json`, stage2):
- MOTA: `0.4449`
- IDSW: `1729`
- Precision: `0.8092`
- Recall: `0.6020`
- HOTA: currently null in saved summary JSON

Comparison (stage2 - stage1):
- MOTA: `+0.2574`
- IDSW: `-193`

## 6. Reproducibility Artifacts

- Training notebook: `stage1_detection_training.ipynb`
- Tracking notebook: `stage2_tracking_pipeline.ipynb`
- Consolidated final notebook: `submission_final.ipynb`
- Outputs: `outputs/`
- Weights: `weights/`

## 7. Notes and Limitations

- No ReID module was integrated (ByteTrack-only association).
- Tracking quality is sensitive to detector confidence calibration and domain shift.
- For GitHub hosting of `.pth` checkpoints (>100 MB), Git LFS is required.