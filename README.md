# RoadGuard AI prototype

A dependency-free interactive website prototype based on the supplied RoadGuard AI deck. It simulates IMU/vibration road-damage detection, recalculates a risk score, presents driver alerts, updates a hazard-map concept and demonstrates the crash-response check-in.

## Run

Open `index.html` directly in a modern browser. For a local server, run this from this folder:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

Use **Simulate road impact** to trigger the full high-risk interaction and **Reset trip** to return to normal monitoring.
