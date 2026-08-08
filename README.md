# Browser-Based Hand Gesture Recognition

A Naruto-themed browser demo that uses MediaPipe Hands to detect open-hand gestures and charge chakra.

## Features

- Real-time hand tracking using MediaPipe Hands
- Open-hand detection for left/right gesture control
- Visual chakra meter with glowing progress animation
- Naruto/Rasengan and Sasuke/Chidori activation effects
- Burst sound effects for Rasengan and Chidori
- Web Audio-powered charging sound for low-latency audio playback

## How to use

1. Open `index.html` in a browser that supports webcam access.
2. Allow camera permission when prompted.
3. Hold your left or right hand open in view of the camera.
4. The chakra meter fills while an open hand is detected.
5. When the meter reaches 100%, the current jutsu animation triggers.

## Controls

- **Left hand open:** Naruto/Rasengan charge
- **Right hand open:** Sasuke/Chidori charge

## Tech stack

- HTML/CSS/JavaScript
- MediaPipe Hands via CDN
- Canvas API for hand skeleton rendering
- Web Audio API for audio playback and low-latency charge sound

## Notes

- Use a modern browser with webcam support.
- The first interaction (tap/click) may be required to unlock audio playback.
- Serve the project via a local server if browser restrictions prevent webcam access from a file URL.

## Run Locally

If you need to run the demo from a local server, use one of these commands from the project folder:

- Python 3: `python3 -m http.server 8000`
- Node.js: `npx http-server .`

Then open `http://localhost:8000` in your browser.
