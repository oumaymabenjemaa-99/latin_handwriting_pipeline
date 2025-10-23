# Latin Handwriting Detection Pipeline (YOLOv8)

**Last updated:** 2025-10-23

## Overview
End-to-end Latin handwriting detection and OCR extraction pipeline.
This repo stores exported models, cropped regions, and OCR outputs.

**Model:** YOLOv8n  
**Training:** 50 epochs @1280px  
**Performance:** P=0.972 | R=0.999 | mAP50=0.994 | mAP50-95=0.864  
**Exports:** `.pt`, `.onnx`, `.torchscript`, OCR pages + CSV.

### Output Summary
- Model weights and data in `artifacts_latin_v1/`
- OCR text and CSV files for 295 crops / 25 pages
- Source pipeline executed in Google Colab (T4 GPU)

---
_This repository contains the Latin stage of BiScript-YOLO work._
