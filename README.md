# AI-Powered Vision-Based Virtual Mouse Using Real-Time Hand Gesture Recognition

## Project Overview
This project is a Python-based Virtual Mouse that allows users to control their computer using hand gestures in real time through a webcam.

It provides a touch-free way to operate a computer without using a physical mouse.

## Technologies Used
- Python
- OpenCV
- MediaPipe
- NumPy
- PyAutoGUI
- Tkinter

## Features
- Real-time hand detection
- Cursor movement using hand gestures
- Left and right click
- Scrolling
- Zoom control
- Screenshot functionality
- Login interface

## How It Works
1. The webcam captures hand movements.
2. MediaPipe detects hand landmarks.
3. Python processes the hand gestures.
4. PyAutoGUI performs the corresponding mouse actions.

## Installation
Install the required libraries:

```bash
pip install opencv-python mediapipe numpy pyautogui
```

## How to Run
Run the Python file:

```bash
python virtualmouse8.py
```

## Conclusion
This project demonstrates how computer vision and hand gesture recognition can be used to control a computer without a physical mouse.
