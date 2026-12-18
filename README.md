# GestureOS — AI-Based Hand Gesture Laptop Controller

Control your Windows laptop touch-free using your webcam and real-time MediaPipe AI hand tracking + a built-in trainable custom neural network gesture classifier.

## Features
- **Real-Time AI Hand Tracking**: Uses MediaPipe `HandLandmarker` (21 3D hand landmarks) with live HUD skeleton overlay, FPS counter, and active cursor ROI box.
- **Mouse, Clicks & Scrolling**:
  - **Point (Index)**: Smooth cursor movement with adaptive EMA smoothing and anti-jitter deadzone.
  - **Pinch (Thumb + Index)**: Left click (tap) or Drag & Drop (hold pinch and move).
  - **Pinch (Thumb + Middle)**: Right click.
  - **Two Fingers (Peace)**: Move hand up/down to scroll smoothly.
- **System Controls (Windows)**:
  - **Three Fingers**: Continuous Volume Slider (move hand up/down).
  - **Four Fingers**: Continuous Screen Brightness Slider (move hand up/down).
  - **Closed Fist / Thumbs Up / Thumbs Down**: Mute toggle, Volume Up, Volume Down.
- **Media, Presentation & Window Shortcuts**:
  - **Open Palm**: Play / Pause media (or Start Slideshow in Presentation mode).
  - **Swipes (Left / Right / Up / Down)**: Next/Prev Track or Slide, Maximize/Minimize window.
  - **Rock Sign / Call Sign**: Screenshot (saved to `screenshots/`) and `Alt+Tab` window switcher.
- **Custom AI Gesture Trainer**:
  - Record 60 samples of any hand pose directly from the webcam and train an MLP neural network (`scikit-learn`) in seconds to bind your own custom gestures to any laptop action.
- **Safety First**:
  - Starts in **PAUSED** mode by default. Press **`F8`** anywhere on your laptop (or toggle **Control Laptop** in the app) to arm/pause gesture control at any time.

## Quick Start

1. **Double-click `run.bat`**, or run from PowerShell:
   ```powershell
   .\.venv\Scripts\python.exe main.py
   ```
2. Wait for the webcam HUD to appear, position your hand inside the frame, and press **`F8`** (or toggle **Control Laptop (F8)**) to arm control.
3. Switch profiles in **Modes & Tuning** (`All-in-One`, `Mouse & Scroll`, `Media & System`, `Presentation`, or `Custom AI Only`), customize any gesture in **Gesture Map**, or record new poses in **Custom AI Trainer**.

## Project Structure
- `main.py` — Application entry point
- `src/config.py` — Profiles, gesture/action registry, and `config.json` persistence
- `src/hand_tracker.py` — MediaPipe `HandLandmarker` wrapper and skeleton renderer
- `src/gesture_engine.py` — Geometric pose, dynamic swipe, and custom AI classifier engine
- `src/custom_classifier.py` — 78-dim scale/translation-invariant feature extractor and MLP trainer
- `src/laptop_controller.py` — Windows mouse, `pycaw` audio, brightness, media, and shortcut controller
- `src/ui_app.py` — `customtkinter` desktop application and live webcam HUD
- `tests/test_pipeline.py` — Unit tests for config, pose detection, custom AI training, and MediaPipe tracker
