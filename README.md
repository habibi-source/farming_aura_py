# Farming Aura ASCII Animation

Convert `farming_aura.mp4` into green ASCII frames and play them in the terminal.

## Requirements

- Python 3.9 or newer
- OpenCV for Python (`opencv-python`)

Install the dependency from the included requirements file:

```bash
python -m pip install -r requirements.txt
```

Alternatively, install OpenCV directly:

```bash
python -m pip install opencv-python
```

## Run

Extract or clone the repository, make sure `farming_aura.mp4` is in the same directory as `ascii.py`, then run:

```bash
python ascii.py
```

Press `Ctrl+C` to stop the animation. The video path, output width, character ramp, and optional `MAX_DURATION` can be adjusted near the top of `ascii.py`. `MAX_DURATION` limits how many seconds of video are loaded; the current playback loop repeats those frames until you stop it with `Ctrl+C`.

## Troubleshooting

The script exits with an error if the video is missing, cannot be opened, or contains no readable frames. Check that the MP4 is in the expected directory and can be decoded by OpenCV.

## Recent updates

- Added a setup guide and dependency list.
- Clarified input validation and playback duration behavior.
