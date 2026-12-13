# Makar Maze Run

3D browser game with the user-provided soundtrack.

## Android APK
This project uses Capacitor. The included GitHub Actions workflow builds a debug APK on pushes to main or manually from Actions. Download the run artifact named makar-maze-debug-apk.

## iPhone website
The publish-site workflow deploys the contents of public/ to GitHub Pages. The published page is public, including pavel.mp3. After the first push, make sure GitHub Pages is enabled with GitHub Actions as its source if the workflow requests setup.

## Controls
Desktop: WASD, hold and drag mouse to rotate the camera, wheel to zoom, E to buy, Q to walk sideways.
Touch screens: left joystick to walk, drag the right side to look, pinch to zoom.
