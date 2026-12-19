# Dataset Documentation — KENNY-YOLO Hand Gesture Dataset (`gesture_captures_v4`)

## 1. Dataset Source & Preparation Workflow

- **Dataset Collection Tool:** **Kenny-YOLO Dataset Creator** (`src/vision/frontend/dataset-creator.html`, `src/vision/frontend/js/dataset_creator.js`, and FastAPI endpoint `POST /dataset/capture` in `src/vision/app/api/routes.py`).
  - Uses **MediaPipe Hand Landmarker** (`@mediapipe/tasks-vision`) to verify live hand poses and save clean training JPEGs paired with 21-landmark JSON annotations at up to 3 frames/second.
- **Dataset Preparation Script:** `src/training/training/prepare_gesture_capture_dataset.py` builds the chronological `70% / 15% / 15%` train/validation/test splits (`gesture_captures_v4`) while keeping left/right directional labels intact.
- **Dataset Access:**
  - Representative sample images for all 5 target classes are stored directly in [`samples/`](samples/).
  - **Full 2,500-Image Dataset Archive (External Storage / Private Instructor Access):** `[Insert Google Drive / OneDrive Dataset Link Here]` *(or contact the contributors for private access).*

---

## 2. Target Classes / Categories (5)

| Index | Class Name | Robot Command | Description |
| :---: | --- | :---: | --- |
| `0` | `circle` | `SWAY` | Thumb and index finger forming a closed circle/loop |
| `1` | `open_palm` | `STOP` | All fingers extended upright (open hand) |
| `2` | `point_left` | `TURN_LEFT` | Index finger pointing left, other fingers folded |
| `3` | `point_right` | `TURN_RIGHT` | Index finger pointing right, other fingers folded |
| `4` | `thumbs_up` | `MOVE_FORWARD` | Fist closed with thumb extended upward |

---

## 3. Number of Samples & Split Breakdown

- **Total Samples:** **2,500 images** (`500` per class)
- **Training Set (70%):** **1,750 images** (`350` per class)
- **Validation Set (15%):** **375 images** (`75` per class)
- **Testing Set (15%):** **375 images** (`75` per class)

| Class | Total | Training Set (70%) | Validation Set (15%) | Testing Set (15%) |
| --- | ---: | ---: | ---: | ---: |
| `circle` | 500 | 350 | 75 | 75 |
| `open_palm` | 500 | 350 | 75 | 75 |
| `point_left` | 500 | 350 | 75 | 75 |
| `point_right` | 500 | 350 | 75 | 75 |
| `thumbs_up` | 500 | 350 | 75 | 75 |
| **Total** | **2,500** | **1,750** | **375** | **375** |

---

## 4. Representative Sample Images (`dataset/samples/`)

| `circle` | `open_palm` | `point_left` | `point_right` | `thumbs_up` |
| :---: | :---: | :---: | :---: | :---: |
| ![circle](samples/circle.jpg) | ![open_palm](samples/open_palm.jpg) | ![point_left](samples/point_left.jpg) | ![point_right](samples/point_right.jpg) | ![thumbs_up](samples/thumbs_up.jpg) |
