# AutoMirror: AI-Based Automatic Side Mirror Adjustment

AutoMirror is a computer-vision system that automatically adjusts a vehicle's side mirrors to match the driver's head position. A webcam tracks 468 facial landmarks with MediaPipe Face Mesh, estimates head yaw, pitch, and roll, and drives pan/tilt servos on each mirror so the driver keeps a consistent view of the road and surrounding traffic.

The project includes a web dashboard for live monitoring, manual mirror control, driver profiles, and a guided calibration routine.

## Features

- **Real-time head pose estimation** using MediaPipe Face Mesh (yaw, pitch, roll, and landmark count)
- **Automatic mirror adjustment** that responds to changes in head position relative to a calibrated baseline
- **Smart calibration** that records the driver's neutral seating position with a three-second countdown
- **Manual override** with hold-to-repeat controls for each mirror on both axes
- **Driver profiles** to save, load, and delete mirror positions per driver
- **Emergency centre** to return both mirrors to their neutral position immediately
- **Live dashboard** showing the camera feed, angle readouts, servo positions, and frame rate

## Tech Stack

| Component       | Technology                     |
|-----------------|--------------------------------|
| Backend         | Python, Flask                  |
| Computer vision | OpenCV, MediaPipe Face Mesh    |
| Numerical logic | NumPy                          |
| Frontend        | HTML, CSS, vanilla JavaScript  |

## Project Structure

```
automirror/
├── server.py            # Flask server, camera capture, pose estimation, servo control
├── requirements.txt     # Python dependencies
├── templates/
│   ├── menu.html        # Main dashboard
│   └── calibration.html # Smart calibration page
└── static/
    ├── style.css        # Dashboard styling
    └── app.js           # Dashboard logic and API polling
```

## Requirements

- Python 3.12 (64-bit)
- A webcam facing the driver
- Windows, macOS, or Linux
- [Hardware requirements: servo model, microcontroller, and wiring. Add details here.]

> **Note:** MediaPipe's legacy `mp.solutions` API, which this project uses, is available in the `0.10.x` series. Newer releases (1.x) remove it, so install the pinned version shown below.

## Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/<your-username>/<repository-name>.git
   cd <repository-name>
   ```

2. **Create and activate a virtual environment**

   Windows (PowerShell):
   ```powershell
   py -3.12 -m venv venv
   venv\Scripts\Activate.ps1
   ```

   macOS / Linux:
   ```bash
   python3.12 -m venv venv
   source venv/bin/activate
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

   The recommended `requirements.txt` pins MediaPipe and NumPy:

   ```
   flask>=2.3.0
   opencv-python>=4.8.0
   mediapipe==0.10.14
   numpy<2
   ```

## Usage

1. **Start the server**

   ```bash
   python server.py
   ```

2. **Open the dashboard** at `http://127.0.0.1:5000` in your browser.

3. **Calibrate the system**
   - Click **Calibration** on the dashboard, or go to `/calibration`.
   - Sit in your normal driving position and look straight ahead.
   - Wait until the face indicator turns green.
   - Click **Start AI Calibration** and hold still during the countdown.

4. **Drive.** Mirrors adjust automatically when your head moves away from the calibrated baseline.

5. **Manual control.** Click any mirror arrow button to switch to manual mode. Click **Auto** to return to automatic control.

6. **Save a profile.** Enter a name in the profile panel and click save. Select a saved profile and click load to restore its mirror positions.

## How It Works

1. OpenCV captures frames from the webcam.
2. MediaPipe Face Mesh detects 468 facial landmarks in each frame.
3. The server estimates head yaw, pitch, and roll from the landmark geometry.
4. Calibration stores the driver's neutral head pose as the reference.
5. The controller computes the difference between the current pose and the reference, then maps it to horizontal and vertical mirror angles for each side. Angles are clamped to safe limits (±25° horizontal, ±20° vertical in the dashboard).
6. Commands are sent to the servos, and the dashboard polls `/api/mirror_state` every 150 ms to refresh its display.

## API Endpoints

| Method | Endpoint                 | Description                                    |
|--------|--------------------------|------------------------------------------------|
| GET    | `/api/mirror_state`      | Current pose, mirror angles, and servo values  |
| GET    | `/video_feed`            | MJPEG stream from the camera                   |
| POST   | `/api/calibrate`         | Capture the neutral head pose                  |
| POST   | `/api/manual_adjust`     | Adjust one mirror axis by a delta              |
| POST   | `/api/reset_mirrors`     | Center both mirrors and clear calibration      |
| GET    | `/api/profiles`          | List saved driver profiles                     |
| POST   | `/api/profiles/save`     | Save the current mirror position as a profile  |
| POST   | `/api/profiles/load`     | Load a saved profile                           |
| POST   | `/api/profiles/delete`   | Delete a saved profile                         |

> Verify these endpoints against `server.py` before publishing.

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `AttributeError: module 'mediapipe' has no attribute 'solutions'` | Install `mediapipe==0.10.14`. Versions 1.x removed the legacy API. |
| Camera feed is blank | Close other applications using the webcam, or change the camera index in `server.py`. |
| "No Face" status persists | Improve lighting and face the camera directly. |
| Calibration fails | Make sure a face is detected before starting. |

## Roadmap

- [ ] Replace the webcam-based control loop with a smoothing filter to reduce servo jitter
- [ ] Add automated tests for pose estimation
- [ ] Support multiple cameras and driver detection
- [ ] Add a Dockerfile for reproducible setup

## Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request.

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push the branch (`git push origin feature/your-feature`)
5. Open a pull request

## License

[Choose a license, such as MIT, and add a LICENSE file.]

## Acknowledgments

- [Google MediaPipe](https://developers.google.com/mediapipe) for Face Mesh
- [OpenCV](https://opencv.org/) and [Flask](https://flask.palletsprojects.com/)
