# Trained Model & Weights — KENNY-YOLO (`gesture_captures_v4`)

## 1. Model / Architecture Overview

- **Architecture:** **YOLO11n-cls** (Ultralytics classification backbone, `ultralytics==8.4.189`, PyTorch `2.15.0+cpu`)
- **Model File:** [`best.pt`](best.pt) (`3.1 MB` — stored directly in this repository)
- **Metadata & Provenance:** [`metadata.json`](metadata.json) (`SHA-256: adf199618ae6cb86e26b8d2c32f673dbaf3721564f72ebdb9b4ffaa5f56fef08`)
- **Input Specification:** `224 × 224` RGB (`full-frame letterbox`)
- **Training Configuration (`src/training/configs/gesture_captures_v4.yaml`):**
  - `10` epochs, `batch = 64`, `AdamW` (`lr0 = 0.001`, `cos_lr = true`), `dropout = 0.15`, `freeze = 7`, `seed = 42`
  - Directional augmentation profile (preserves `point_left` vs. `point_right` orientation)
- **Held-Out Test Accuracy (`n = 375`):** **96.80%**

---

## 2. Recognized Classes / Categories (5)

| Class ID | Class Label | Mapped ESP32 Robot Command |
| :---: | --- | :---: |
| `0` | `circle` | `SWAY` |
| `1` | `open_palm` | `STOP` |
| `2` | `point_left` | `TURN_LEFT` |
| `3` | `point_right` | `TURN_RIGHT` |
| `4` | `thumbs_up` | `MOVE_FORWARD` |

---

## 3. Instructions for Loading and Using the Model

### Option A: Load Directly with Ultralytics in Python
```python
from ultralytics import YOLO

model = YOLO("models/best.pt")
results = model.predict("dataset/samples/thumbs_up.jpg", imgsz=224, verbose=False)

probs = results[0].probs
label = results[0].names[probs.top1]
confidence = float(probs.top1conf)
print(f"Predicted Gesture: {label} ({confidence:.2%})")
```

### Option B: Run in the Full Kenny Vision Lab Server
```bash
cd src/vision
GESTURE_MODEL=../../models/best.pt uvicorn app.main:app --host 0.0.0.0 --port 8000
```
Then open `http://127.0.0.1:8000/` for live webcam/phone gesture recognition and ESP32 wireless control.
