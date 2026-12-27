# Air Instruments

Air Instruments is a Windows-friendly Python project that uses a webcam and
MediaPipe hand landmarks to play synthesized instruments in the air. It includes
four desktop modes, a browser-based two-player mode, and a tracking-only
diagnostic.

## Modes

### Desktop

- **Piano** - two hands, five chord notes per hand.
- **Guitar** - one hand; thumb switches Major/Minor, while the other four
  fingers pluck four chords.
- **Octapad** - two hands control eight electronic drum pads. With one hand,
  the thumb switches between the two banks.
- **Air Drums** - a two-dimensional drum kit controlled by palms, index
  fingertips, or red/blue stick tips.

### Browser multiplayer

The multiplayer mode uses a Python WebSocket server and WebRTC:

- two players join the same room code;
- each browser sends low-resolution frames to the Python server for MediaPipe
  tracking;
- WebRTC carries the live webcam video between players;
- each browser synthesizes its own audio, so microphone audio is not sent.

The browser supports Piano, Guitar, and Octapad. It does not run the desktop
Air Drums mode.

## Project structure

```text
Gesture-Musician/
├── run.py                         # Desktop, tracking-test, and multiplayer launcher
├── requirements.txt               # Python dependencies
├── tunnel.py                      # Optional ngrok tunnel helper
├── assets/models/
│   ├── .gitkeep
│   └── README.md                  # Model download information
├── src/air_instruments/
│   ├── app.py                     # Desktop instrument loop
│   ├── audio.py                   # Synthesized Pygame audio
│   ├── config.py                  # Notes, thresholds, camera, and model paths
│   ├── diagnostics.py             # Tracking-only camera test
│   ├── drums.py                   # Two-dimensional air drums
│   ├── gestures.py                # Finger-state and thumb classification
│   ├── menu.py                    # Desktop instrument chooser
│   ├── model.py                   # First-run MediaPipe model download
│   ├── rendering.py               # OpenCV overlays and virtual layouts
│   ├── tracking.py                # Shared MediaPipe and webcam interface
│   ├── instruments/
│   │   ├── piano.py
│   │   ├── guitar.py
│   │   └── octapad.py
│   └── multiplayer/
│       └── server.py              # aiohttp room server and Python tracker
├── web/
│   ├── index.html                 # Multiplayer page
│   ├── client.js                  # WebRTC, tracking, gesture, and Web Audio logic
│   └── style.css
└── tests/
    ├── test_gestures.py
    ├── test_drums.py
    └── test_multiplayer_slots.py
```

## Requirements

- Windows 10/11, 64-bit
- Python 3.11, 64-bit
- A webcam and active audio output device
- Internet access for the first MediaPipe model download

The Python dependencies are:

- `mediapipe` for hand landmarks
- `opencv-contrib-python` for webcam capture and rendering
- `pygame` for desktop audio and the chooser
- `numpy` for audio synthesis
- `aiohttp` for the multiplayer server

## Installation on Windows

Open the project folder in VS Code or PowerShell and create a virtual
environment:

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, allow scripts for the current terminal only:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

The MediaPipe model is downloaded automatically to
`assets/models/hand_landmarker.task` when a mode first needs it. The model binary
is intentionally ignored by Git.

## Run the desktop app

```powershell
python run.py
```

Choose an instrument in the Pygame window:

- `P` - Piano
- `G` - Guitar
- `O` - Octapad
- `D` - Air Drums
- `Q` or `Esc` - close the chooser

Press `Q` or `Esc` in the OpenCV instrument window to exit.

### Piano

- Show one hand on each side of the mirrored camera view.
- The left side plays the low chord set; the right side plays the high chord set.
- Bend a finger to play its chord. Straighten it to arm the chord again.
- A single visible hand uses whichever side of the frame it occupies.

### Guitar

- Show one hand.
- Thumb UP selects Major mode; Thumb DOWN selects Minor mode.
- Bend Index, Middle, Ring, or Pinky to play and sustain the mapped chord.
- Straighten the finger to release it.

### Octapad

- With two hands, the left hand controls Pads 1-4 and the right hand controls
  Pads 5-8.
- With one hand, Thumb UP selects Bank A and Thumb DOWN selects Bank B.
- Index, Middle, Ring, and Pinky trigger the four pads in the selected bank.
- In two-hand mode, the thumb can trigger Cowbell on the left or Ride on the
  right.

### Air Drums

- `H` - switch between hand-palm and index-fingertip tracking.
- `S` - switch to red/blue stick-tip tracking.
- `F` - toggle between palm and fingertip tracking while in hand mode.
- `R` - restore the default pad heights.
- `Space` - play the kick drum.
- `Q` or `Esc` - exit.

The drum pads are positioned in 2D and can be dragged vertically with the
mouse. The kit uses hand/palm position, fingertip position, or coloured stick
tips; it does not use depth or foot tracking.

## Tracking-only test

Run the camera and landmark diagnostic without starting audio or the chooser:

```powershell
python run.py --test-tracking
```

The test supports up to two hands and displays the thumb measurements and
finger states used by the gesture classifier.

## Run browser multiplayer

Start the server from the project folder:

```powershell
python run.py --multiplayer --host 0.0.0.0 --port 8080
```

Then open:

- `http://localhost:8080` on the host machine;
- `http://<host-LAN-IP>:8080` on another device on the same network.

For same-machine testing, `localhost` is a secure browser context and camera
access is allowed. Browsers generally require HTTPS for camera access from a
remote device. For two laptops, deploy the server behind HTTPS or use an HTTPS
tunnel.

Both players must enter the same room code. One room supports two players.

### Open it from the Musicians app

The [musician](https://github.com/Smit-Pandit/musician) web app shows this page
behind its **Game** button and starts the server itself. Clone this repository
inside that project's folder, or set `GAME_DIR` in its `.env` to this folder.
A server that is already running on `GAME_PORT` is reused.

### Browser controls

1. Click **Join room** and allow camera access.
2. Choose Piano, Guitar, or Octapad.
3. Show your palm clearly in the video.
4. Straighten a finger to arm it, then bend it to play.

The server runs the same `HandTrackingEngine` and gesture classification used
by the desktop app. The browser receives hand states and landmarks, then
synthesizes notes with the Web Audio API.

### Optional ngrok tunnel

`tunnel.py` can expose the local multiplayer server through ngrok. Install the
optional package in the virtual environment:

```powershell
python -m pip install pyngrok
python tunnel.py <ngrok-authtoken>
```

The token can instead be supplied with the `NGROK_AUTHTOKEN` environment
variable. Start `python run.py --multiplayer` before starting the tunnel.

## Tests

Run the unit tests from the project folder:

```powershell
$env:PYTHONPATH = "src"
python -m unittest discover -s tests
```

The tests cover:

- image-space thumb geometry and state transitions;
- air-drum stroke detection, stick colours, and hand-label swapping;
- multiplayer hand-to-slot assignment, instrument selection, and configuration.

The unit tests do not replace a real webcam and audio check.

## Troubleshooting

### Model download fails

Check internet access and run the app again. The model is saved under
`assets/models/`. Delete a partial `.part` file if a previous download was
interrupted.

### Webcam cannot open

Close applications that may be using the camera, including Teams, Zoom, and
browser camera tabs. Check Windows Settings > Privacy & security > Camera.

### Browser camera permission is blocked

Use `http://localhost:8080` for same-machine testing or HTTPS for a remote
device. If permission was blocked previously, open the site information menu,
allow Camera, and reload the page.

### No sound

Check Windows output volume and ensure an active output device is selected.
The desktop app raises a clear error if Pygame cannot initialize the mixer.

### Fingers are misclassified

Keep your palm facing the camera, keep your fingers inside the frame, and avoid
extreme hand angles. The gesture rules are geometric and remain sensitive to
camera angle and lighting.

### Multiplayer tracking fails

Confirm that `requirements.txt` is installed, the model is present or can be
downloaded, and the server terminal does not show a tracker exception. Browser
tracking errors are shown below the local video panel.

## Notes

- The desktop app synthesizes all notes locally; it does not use recorded
  samples.
- Guitar and piano tones are synthesized approximations.
- WebRTC uses Google's public STUN server. Restrictive networks may require a
  TURN server.
- The multiplayer server pairs at most two clients per room and has no shared
  score, recording, or song timeline.
