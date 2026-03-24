# Sign Language Detection Project Guideline

## 1. System Constraints (Critical)
- **Target Hardware:** CPU-only (Intel i5, 8GB RAM).
- **Optimization Goal:** High FPS (Frames Per Second) with low CPU overhead.
- **Strict Rule:** Avoid heavy Deep Learning frameworks (YOLO, Large CNNs). Use Mediapipe + Scikit-Learn.

## 2. Tech Stack
- **Language:** Python 3.9+
- **Vision:** OpenCV (cv2)
- **Landmark Extraction:** Mediapipe (Hand Module)
- **Classifier:** Scikit-Learn (Random Forest)
- **Environment:** VS Code

## 3. Recommended VS Code Extensions
- **Python (Microsoft):** Essential for linting and debugging.
- **Pylance:** For high-performance language support.
- **Jupyter:** Useful for rapid prototyping of data collection.

## 4. Project Structure
- `/data`: Storage for collected landmark coordinates (CSV/Pickle).
- `/models`: Saved trained model files (.p or .joblib).
- `collect_data.py`: Script to capture hand signs via webcam.
- `train_model.py`: Script to train the classifier.
- `inference.py`: Real-time detection script.

## 5. Coding Standards
- Use modular functions for hand detection and coordinate normalization.
- Document every function with docstrings.
- Ensure webcam resources are properly released on exit.