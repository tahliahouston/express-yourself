# Express Yourself

A real-time expression and gesture detector that turns your webcam reactions
into memes. Pull a face or make a gesture and the matching image or GIF follows
your face on screen. You can also publish the result as a virtual camera for
Zoom, Google Meet, Teams, Discord, or OBS.

## Reactions

Express Yourself includes 14 reactions:

- time out
- heart hands
- hands over face
- crashing out
- dancing
- nose pinch
- flirty
- hand up
- tongue out
- gasp
- disgust
- talking to the wall
- side-eye
- spinning/leaving frame

## Setup

Use Python 3.11 or 3.12.

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

The MediaPipe model files are included, so the detector can start without
downloading them.

## Calibrate once

Calibration learns what your neutral face looks like, which makes expression
detection much more reliable. Look at the camera with a relaxed face for seven
seconds:

```powershell
python express_yourself.py --calibrate
```

This creates a local `calibration.json`. It is ignored by Git because it is
specific to your face and camera.

## Run

Preview and virtual camera:

```powershell
python express_yourself.py
```

Preview only:

```powershell
python express_yourself.py --no-vcam
```

If the wrong webcam opens, try `--camera 1`. For a lighter workload, use
`--size 640x480`.

### Controls

| Key | Action |
| --- | --- |
| `q` | Quit |
| `d` | Toggle the diagnostics HUD |
| `c` | Recalibrate |
| `1`–`9`, `0`, `-`, `=`, `[`, `]` | Preview each reaction for two seconds |

## Use it in a video call

Install and open OBS Studio once so its virtual-camera driver is available.
Start Express Yourself before opening your meeting app, then choose **OBS
Virtual Camera** as the camera in Zoom, Meet, Teams, or Discord.

If no virtual-camera backend is installed, the app falls back to preview mode
instead of crashing.

## Change a meme

Replace the matching file in `assets/`. For example, replace `heart.jpeg` with
`heart.png` or `heart.gif`. PNG, JPEG, and animated GIF files are supported,
including transparency and GIF frame timing.

The asset stems are:

```text
time_out, heart, cover_nose, crashing_out, dance, nose_closed, flirty,
hand_up, tongue_out, open_mouth, disgusted, talking_to_wall, suspicious, spin
```

Files may have a prefix, so `my_heart.gif` still matches the `heart` reaction.
A missing asset displays a red placeholder instead of stopping the app.

## How it works

MediaPipe tracks face landmarks and blendshapes, both hands, and upper-body
pose. Measurements are normalized to face size, then compared with your neutral
calibration. A reaction must persist for several frames before it fires, which
reduces flicker and accidental triggers. The chosen meme is scaled and anchored
to the detected face.

The main tuning sections in `express_yourself.py` are `POSES`, `Z`, `FLOOR`,
`ARM`, and `decide()`.
