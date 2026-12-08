# Real-Time Driver Drowsiness Detection with Voice Alerts

A Python webcam prototype that uses OpenCV and MediaPipe to monitor
eye closure, head position, and mouth opening in real time.

## How it works

- Calculates the Eye Aspect Ratio (EAR) for both eyes to detect prolonged closure.
- Compares eye and ear positions with an upright baseline to detect head drops.
- Uses facial landmarks to measure sustained mouth opening.
- Displays the detection status and plays a pyttsx3 voice alert when the
  alert condition lasts for two seconds. Speech runs in a background thread
  so the webcam feed can keep updating.

## Run locally

1. Install the dependencies using `python -m pip install -r requirements.txt`.
2. Open `driver.ipynb` in VS Code or Jupyter and run the cells in order.
3. Face the camera and sit upright when the webcam starts to set the baseline.
4. Press `s` in the OpenCV window to stop the camera.

## Limitations

Lighting, camera angle, and face visibility can affect detection.
Talking or looking down may also trigger an alert.