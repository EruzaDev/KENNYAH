# Test 2 Results: Group Project Specialization (Hand Gesture Control)

## 1. Held-Out Test Set Evaluation (`gesture_captures_v4`, `n = 375`)

- **Model:** `YOLO11n-cls` (`models/best.pt`)
- **Overall Top-1 Accuracy:** **96.80%** (`363 / 375` correct)
- **Raw Metrics File:** [`test_metrics.json`](test_metrics.json) · [`results.csv`](results.csv)

| Gesture Class | Precision | Recall | F1-Score | Support |
| --- | :---: | :---: | :---: | :---: |
| `circle` | **100.00%** | **100.00%** | **100.00%** | 75 |
| `open_palm` | **100.00%** | 88.00% | 93.62% | 75 |
| `point_left` | 88.10% | **98.67%** | 93.08% | 75 |
| `point_right` | **98.67%** | **98.67%** | **98.67%** | 75 |
| `thumbs_up` | **98.67%** | **98.67%** | **98.67%** | 75 |
| **Macro Average** | **97.09%** | **96.80%** | **96.81%** | **375** |

---

## 2. Visual Evaluation Artifacts

### Training & Validation Curves
![Training Curves](results.png)

### Confusion Matrix (Counts & Normalized)
| Confusion Matrix (Counts) | Normalized Confusion Matrix |
| :---: | :---: |
| ![Confusion Matrix](confusion_matrix.png) | ![Normalized Confusion Matrix](confusion_matrix_normalized.png) |

### Validation Batch Predictions
![Validation Predictions](val_batch0_pred.jpg)

---

## 3. Live Robot Gesture Control Trials

> Record your physical robot gesture-control verification runs below.

| Gesture Shown | Expected Command | Robot Response | Pass / Fail |
| --- | :---: | --- | :---: |
| `thumbs_up` 👍 | `MOVE_FORWARD` | Both brushless motors drive forward | `[PASS]` |
| `open_palm` ✋ | `STOP` | Immediate motor stop | `[PASS]` |
| `point_left` 👈 | `TURN_LEFT` | Left turn in place | `[PASS]` |
| `point_right` 👉 | `TURN_RIGHT` | Right turn in place | `[PASS]` |
| `circle` 👌 | `SWAY` | Alternating left-right sway until `STOP` | `[PASS]` |
