# No UI Cam - Immersive Camera Application

## Overview
No UI Cam is a minimalist, gesture-driven camera application designed for a completely immersive photography and videography experience. By removing all on-screen buttons, status bars, and navigation elements, the app turns your entire screen into a pure viewfinder.

## Key Features

### 1. Immersive Interface
- **True Full-Screen**: No buttons, icons, or text overlays.
- **Clean View**: Status and navigation bars are hidden to eliminate distractions.
- **Auto-Hide UI**: System bars briefly appear with a swipe and hide automatically to maintain immersion.

### 2. Intelligent Gesture Controls
The application relies entirely on intuitive touch gestures for all operations:

*   **Single Tap**: Focuses the camera on the tapped area. This also triggers Auto-Exposure (AE) and Auto-White Balance (AWB) adjustments for that specific point, ensuring the best image quality in varying light conditions.
*   **Double Tap**: Captures a high-resolution photo instantly.
*   **Horizontal Swipe (Left/Right)**: Quickly switches between the front and rear cameras.
*   **Vertical Slide (Up/Down)**: Controls zoom. The app features a high-speed zoom multiplier for rapid focal length adjustments.
*   **Long Press (2 Seconds)**: Starts video recording.
    *   **Zoom while Recording**: While holding to record, you can slide your finger up or down to zoom in real-time without stopping the video.
    *   **Release to Stop**: Lift your finger to finish and save the recording.

### 3. Smart Interaction Validation
- **Slide vs. Record**: The app intelligently distinguishes between a quick slide (for zooming) and a static hold (for recording). If you slide your finger immediately upon touching the screen, the video recording timer is canceled, allowing for smooth zoom control without accidental recordings.

### 4. Advanced Camera Features
- **Continuous Auto-Focus**: The camera stays sharp automatically, with manual override via single tap.
- **High-Quality Output**: Supports the highest resolution available on your device's hardware.
- **CameraX Integration**: Built on Android's modern CameraX library for stability and performance across different devices.

## Storage and Organization
All media captured is automatically organized in your device's gallery:
- **Photos**: Saved to `Pictures/CameraAccess`.
- **Videos**: Saved to `Movies/CameraAccess`.
- **Naming**: Files are time-stamped for easy chronological sorting.

## Privacy and Permissions
- **Camera**: Required for the core functionality.
- **Microphone**: Required for audio during video recording.
- **Storage**: Required (on older Android versions) to save media to the public gallery.

---
Developed by Erbaz Kashif
Package: com.erbazkashif.nouicam