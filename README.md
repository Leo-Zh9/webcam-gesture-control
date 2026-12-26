# Webcam Gesture Control

## Overview

A real-time hand-tracking system that converts webcam input into mouse control. Uses MediaPipe for hand detection, tracks palm center for cursor movement, and recognizes pinch gestures for left/right clicks. Maps a defined interaction zone to full screen dimensions for edge-to-edge control.

## Technologies & Libraries

- **MediaPipe** - Hand landmark detection and tracking
- **OpenCV** - Video capture, frame processing, and visualization
- **PyAutoGUI** - OS-level mouse control (cursor movement, clicks)
- **NumPy** - Numerical operations for coordinate transformations
- **Python 3.7+** - Runtime environment

## Features

- **Palm-center cursor tracking**: Stable cursor movement using wrist and middle MCP joint midpoint
- **Pinch gesture recognition**: 
  - Left-click: Index finger + thumb pinch
  - Right-click: Middle finger + thumb pinch
- **Two-zone spatial mapping**:
  - Tracking zone (green): Larger detection area for hand presence
  - Mapping zone (red): Inner region mapped 1:1 to full screen dimensions
- **Adaptive smoothing**: Exponential moving average with velocity-based prediction to reduce hand jitter
- **Micro-jitter filtering**: Deadzone threshold (~3px) to ignore involuntary hand tremors
- **Dynamic sensitivity control**: Configurable tracking/mapping scale factors for user comfort

## Installation

```bash
git clone https://github.com/Leo-Zh9/webcam-gesture-control.git
cd webcam-gesture-control
pip install mediapipe opencv-python pyautogui numpy
```

## Usage

```bash
python main.py
```

**Controls:**
- Move palm to control cursor
- Pinch index+thumb for left-click
- Pinch middle+thumb for right-click
- Open palm to enable, fist to disable
- Press 'q' to quit

## Configuration

In `main.py`:
- `TRACKING_SCALE` (default: 0.9) - Size of hand detection zone
- `MAPPING_SCALE` (default: 0.75) - Size of screen-mapped zone

