# Realtime HSV Object Tracking

Track colored objects from a webcam using OpenCV and HSV color filtering.

## Setup

```powershell
uv venv --python 3.12
uv pip install opencv-python numpy
```

## Run

```powershell
.\.venv\Scripts\python main.py
```

Press `q` to quit.

## Tune color

Edit `lower_hsv` and `upper_hsv` in `main.py`:

```python
lower_hsv = np.array([35, 50, 50])   # H, S, V min
upper_hsv = np.array([85, 255, 255]) # H, S, V max
```

Default range targets green objects. Adjust hue for other colors.

## Windows

- `Object Tracking` — live feed with bounding box and center
- `Mask` — binary mask used for detection
