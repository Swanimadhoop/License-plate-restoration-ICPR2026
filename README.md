# Low-Resolution License Plate Recognition
### Temporal Multi-Frame Fusion + Joint SR-OCR Training

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=flat-square&logo=python)
![PyTorch](https://img.shields.io/badge/PyTorch-2.x-orange?style=flat-square&logo=pytorch)
![ICPR 2026](https://img.shields.io/badge/ICPR_2026-Competition_Project-green?style=flat-square)
![Accuracy](https://img.shields.io/badge/Accuracy-68.94%25-brightgreen?style=flat-square)

</div>

## Overview

Low-resolution surveillance footage makes license plate recognition extremely difficult.  
Typical plate crops are as small as **37×17 pixels**, where standard OCR systems fail due to missing character details and motion blur.

This project improves recognition by:
- using **5 consecutive frames** of the same plate,
- applying **super-resolution before OCR**, and
- learning temporal relationships using a **Transformer-based sequence model**.

The system was developed for the **ICPR 2026 Low-Resolution License Plate Recognition Competition**.

---

## Results

| Model | Accuracy |
|---|---|
| Baseline CRNN + BiLSTM | 52.85% |
| Transformer + SR + Temporal Fusion | 64.64% |
| Final AdvSRTransformerV2 | **68.94%** |

---

## Final Architecture

```text
5 LR Frames
    ↓
Super-Resolution Module
    ↓
CNN Feature Extractor
    ↓
3D Spatial Alignment
    ↓
Temporal Transformer Encoder
    ↓
CTC Decoder
    ↓
Predicted License Plate
```

---

## Key Ideas

- Joint SR + OCR training performs better than separate SR training
- Full temporal fusion outperforms weighted temporal averaging
- 3D alignment helps correct inter-frame motion drift
- Edge-aware losses improve character sharpness

---

## Tech Stack

- Python
- PyTorch
- OpenCV
- Transformers
- CTC Loss
- ONNX Runtime

---
## Prediction Examples

| Ground Truth | Prediction | Confidence | Status |
|---|---|---|---|
| AYM1967 | AYM1967 | 0.9993 | ✅ Correct |
| BBY0713 | BBY0713 | 1.0000 | ✅ Correct |
| BBH7G36 | BBH7G36 | 0.9999 | ✅ Correct |
| AZI2320 | AZI2320 | 1.0000 | ✅ Correct |
| EPT7J07 | EPT7J07 | 1.0000 | ✅ Correct |
| AHF4647 | AHF4549 | 0.9984 | ❌ Wrong (pos 4,6) |
| AVI8116 | AVI6116 | 0.9999 | ❌ Wrong (pos 3) |
| SEN8F10 | SEM8F10 | 0.9981 | ❌ Wrong (pos 2) |
| ANR0403 | ANB0403 | 0.9995 | ❌ Wrong (pos 2) |
| RHB7F83 | RHB1F63 | 0.9955 | ❌ Wrong (pos 3,5) |

---

## Deployment

Exported to ONNX for lightweight edge inference.

| Platform | Latency |
|---|---|
| Intel CPU | 116 ms |
---

## Dataset

ICPR 2026 LRLPR-26 Dataset:
- 5-frame low-resolution tracks
- Brazilian license plates
- Night, rain, blur, surveillance conditions

Competition:
https://icpr26lrlpr.github.io/

---

## Author

**Swani Madhoop**  
Integrated M.Sc. Computer Science (AI & Data Science)  
CUSAT
