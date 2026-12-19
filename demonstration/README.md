# Project Demonstration Evidence — KENNY-YOLO

This folder provides organized access to all required **Project Demonstration Evidence** for **KENNY — Hand Gesture-Controlled Autonomous Robot**, showing the completed robot, Computer Vision outputs, Test 1 & Test 2 videos, and the complete **SEE → DECIDE → ACT** workflow.

---

## 1. Photographs of the Completed Robot / System

Add photographs of the completed robot (**1× ESP32, 1× L298N, 1× 2S3P LiPo battery, 2× DC brushless motors**) into [`photos/`](photos/) and link them below:

- **Completed Robot (Full View):** `photos/robot_full.jpg` *(add photo)*
- **Electronics & Wiring (ESP32 + L298N + 2S3P LiPo):** `photos/robot_wiring.jpg` *(add photo)*
- **Camera / Control Station Setup:** `photos/control_setup.jpg` *(add photo)*

---

## 2. Screenshots & Recordings of Computer Vision Outputs

### Sample Captured Gesture Inputs (`cv_samples/`)
| `circle` | `open_palm` | `point_left` | `point_right` | `thumbs_up` |
| :---: | :---: | :---: | :---: | :---: |
| ![circle](cv_samples/circle.jpg) | ![open_palm](cv_samples/open_palm.jpg) | ![point_left](cv_samples/point_left.jpg) | ![point_right](cv_samples/point_right.jpg) | ![thumbs_up](cv_samples/thumbs_up.jpg) |

### Model Validation Prediction Grids
![Validation Batch 0 Predictions](cv_samples/val_batch0_pred.jpg)
![Validation Batch 1 Predictions](cv_samples/val_batch1_pred.jpg)

---

## 3. Video Demonstration — Test 1: Figure-8 Line Detection and Tracking

- **Video Link (Google Drive / YouTube / OneDrive):** `[Insert Test 1 Figure-8 Video Link Here]`
- **Companion Test Log:** [`../results/test_1/README.md`](../results/test_1/README.md)

---

## 4. Video Demonstration — Test 2: Group Project Specialization (Hand Gesture Control)

- **Video Link (Google Drive / YouTube / OneDrive):** `[Insert Test 2 Gesture Control Video Link Here]`
- **What is demonstrated:** Live hand gesture recognition (`thumbs_up`, `open_palm`, `point_left`, `point_right`, `circle`) with MediaPipe hand gating + YOLO11n-cls classification, real-time Wi-Fi HTTP command transmission to the ESP32 (`192.168.4.1`), and physical actuation of the 2 DC brushless motors via the L298N + 2S3P LiPo battery.
- **Companion Results & Metrics:** [`../results/test_2/README.md`](../results/test_2/README.md)

---

## 5. Evidence of the Complete SEE → DECIDE → ACT Process

1. **SEE:** Live camera captures the operator's hand; MediaPipe detects 21 hand landmarks and `YOLO11n-cls` (`models/best.pt`) predicts one of 5 gestures (`96.80%` test accuracy).
2. **DECIDE:** FastAPI inference service validates confidence (`≥ 0.80`) and maps the gesture to `MOVE_FORWARD`, `STOP`, `TURN_LEFT`, `TURN_RIGHT`, or `SWAY`.
3. **ACT:** HTTP `POST /api/command` is sent over Wi-Fi (`KENNY-ESP32`) to the ESP32, which drives the Left & Right DC brushless motors through the L298N at 20 kHz PWM.

---

## 6. Relevant Final Testing Results

- **Held-Out Test Accuracy (`n = 375`):** **96.80%** (`circle`: 100%, `point_right`: 98.67%, `thumbs_up`: 98.67%, `open_palm`: 93.62% F1, `point_left`: 93.08% F1) — see [`../results/test_2/README.md`](../results/test_2/README.md).
- **Training Curves & Confusion Matrices:** [`../results/test_2/results.png`](../results/test_2/results.png) and [`../results/test_2/confusion_matrix.png`](../results/test_2/confusion_matrix.png).
