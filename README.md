# Boston Safety Map — Gesture-Controlled Crime & Traffic Risk Visualizer

**Boston's crime and crash data sits in raw open-data tables most residents never read. This hackathon project turns 262K crime reports and 42K Vision Zero crash records into a 0–100 safety score per police district and an interactive map you zoom with hand gestures.**

Built at the **Cursor Boston × PyData Hackathon**, hosted at Moderna HQ (May 13, 2026).

An interactive, dark-themed Folium map of Boston that overlays crime density, Vision Zero
traffic-crash concerns, and per-district safety scores — and can be **zoomed in and out
using hand gestures** captured live from a webcam via MediaPipe.

---

## What It Does

1. **Pulls live open data** from Boston's CKAN-based open data portal (Analyze Boston) for:
   - Crime incident reports (2023–present)
   - Vision Zero crash/concern records
   - (Optional) School locations — gracefully skipped if the API endpoint is unavailable
2. **Computes a per-police-district safety score** (0–100, higher = safer) from crime
   volume and offense severity.
3. **Renders a multi-layer interactive map** (`boston_safety_map.html`) with:
   - A crime-density heatmap
   - Clustered Vision Zero crash-concern markers
   - District safety-score bubbles, color-coded and sized by score
   - A custom legend and minimap
4. **Adds hands-free navigation**: a live webcam feed tracks both palms with MediaPipe's
   Hand Landmarker; moving palms apart/together sends zoom-out/zoom-in keystrokes to the
   browser tab displaying the map.

---

## Architecture

```
Boston Open Data (CKAN API)
        │
        ▼
 get_boston_data()  ──▶  crime.csv / vision_crash.csv / schools.csv (if available)
        │
        ▼
 Cleaning & feature engineering
   - Lat/Long bounding-box filter (crime)
   - Offense → severity score mapping
   - Per-district aggregation → safety_score
        │
        ▼
 Visualization
   ├─ Plotly bar chart: district safety scores
   └─ Folium map (4 layers): heatmap, crash clusters, schools, safety bubbles
        │
        ▼
 boston_safety_map.html
        │
        ▼
 OpenCV + MediaPipe HandLandmarker
   - Detects 2 hands, measures inter-palm distance frame-to-frame
   - Distance ↑ (0.5s cooldown) → Cmd+"-"  (zoom out)
   - Distance ↓                → Cmd+"="  (zoom in)
   - pyautogui sends the OS-level keystroke to the focused browser window
```

---

## Data Sources

| Dataset | Resource ID | Rows | Notes |
|---|---|---|---|
| Crime Incident Reports (2023–present) | `b973d8cb-eeb2-4e7e-99da-c92938efc9c0` | 262,213 × 17 | Columns: `INCIDENT_NUMBER`, `OFFENSE_CODE_GROUP`, `DISTRICT`, `Lat`, `Long`, etc. |
| Vision Zero Crash Records | `e4bfe397-6bfc-49c5-9367-c879fac7401d` | 42,683 × 10 | Columns: `dispatch_ts`, `mode_type`, `lat`, `long`, etc. Original "Safety Concerns" dataset was retired/GeoJSON-only, so this replaced it. |
| Schools (attempted) | `0046426a-9e5b-4c66-9c49-dee0e7d1875a` | — | Returned `404 Not Found` from the CKAN API at run time; handled with a graceful fallback to an empty DataFrame. |

All data is pulled at runtime via `https://data.boston.gov/api/3/action/resource_show?id=<resource_id>`,
which resolves the current (frequently-rotating) `tmp*.csv` download URL — the portal issues
new temp filenames on each refresh, so hardcoded CSV URLs go stale and 404. Resolving the
resource ID dynamically avoids that.

---

## Safety Score Methodology

```python
severity_map = {
    'Homicide': 10, 'Sex Offender': 9, 'Robbery': 8, 'Aggravated Assault': 8,
    'Burglary': 7, 'Simple Assault': 6, 'Auto Theft': 5, 'Drug Violation': 5,
    'Larceny': 4, 'Vandalism': 3, 'Trespassing': 2, 'Other': 2
}
```

For each district: `raw_risk = crime_count × avg_severity`, min-max normalized to 0–100,
then inverted (`safety_score = 100 - risk_norm`) so higher scores mean safer districts.

**Result (highest to lowest safety score):**

| District | Crime Count | Safety Score |
|---|---|---|
| Outside of Boston | 2 | 100.0 |
| External | 166 | 99.6 |
| A15 | 4,116 | 88.9 |
| E5 | 11,763 | 68.2 |
| A7 | 13,067 | 64.7 |
| E18 | 13,106 | 64.6 |
| E13 | 15,471 | 58.2 |
| D14 | 17,521 | 52.6 |
| C6 | 20,659 | 44.1 |
| B3 | 25,215 | 31.8 |
| A1 | 25,463 | 31.1 |
| C11 | 30,150 | 18.4 |
| B2 | 33,334 | 9.8 |
| D4 | 36,970 | 0.0 |

> Caveat: this is a raw volume/severity heuristic, not population- or area-normalized —
> larger or denser districts will naturally skew toward lower scores.

---

## Gesture Control

Uses MediaPipe's `hand_landmarker.task` model (auto-downloaded on first run) in
`VIDEO` running mode with two-hand detection at 0.7 confidence thresholds.

- Distance between the two palms (landmark 0 of each hand) is tracked frame-to-frame.
- A change greater than `ZOOM_THRESHOLD = 0.04` (normalized coordinates) triggers a zoom
  action, gated by a `ZOOM_COOLDOWN = 0.5s` to prevent repeat-fires.
- Zoom keystrokes (`Cmd+=` / `Cmd+-`) are sent via `pyautogui` in a background thread so
  the OpenCV video loop doesn't stall.
- On-screen overlay draws both hand skeletons, the inter-palm connecting line and
  distance, and a colored status banner ("ZOOM IN" / "ZOOM OUT" / "Show both hands").

---

## Setup

```bash
pip install pandas folium requests mediapipe opencv-python pyautogui numpy flask plotly
```

Run the notebook cells in order:

1. Data fetch cell — pulls crime, vision, and schools data.
2. Cleaning + safety-score cell.
3. Plotly bar chart cell.
4. Folium map-building cell — outputs `boston_safety_map.html`.
5. MediaPipe model download cell — fetches `hand_landmarker.task` once, caches locally.
6. Gesture-control cell — opens the map in your default browser and starts the webcam loop.
   Press **Q** to quit.

**Requirements**: webcam access, macOS (zoom keystrokes use `Cmd+=`/`Cmd+-`; swap for
`ctrl+=`/`ctrl+-` on Windows/Linux), Python 3.14 tested.

### Known Environment Issues (and fixes applied)

| Issue | Cause | Fix Used |
|---|---|---|
| `SSLCertVerificationError` on `pd.read_csv` | macOS Python doesn't ship system CA certs | `ssl._create_default_https_context = ssl._create_unverified_context` |
| `HTTPError: 404` on hardcoded CSV URL | Boston's portal rotates temp download filenames | Resolve URL dynamically via CKAN `resource_show` API each run |
| `KeyError: 'result'` from CKAN API | Resource ID didn't exist / dataset retired | Check `resp.get("success")` before indexing; fallback gracefully |
| `KeyError: 'latitude'` | Actual columns were `Lat`/`Long` or `lat`/`long`, not `latitude`/`longitude` | Auto-detect lat/lon columns via substring match, rename to a common `lat`/`lon` |
| Schools dataset `404` | Resource ID retired/incorrect | Wrapped in a fallback that returns an empty DataFrame and disables the schools layer |
| `NameError: msg` | Variable used before being defined in the "no hands detected" branch | Define `msg` before it's used in `cv2.putText` |

---

## Project Info (for submission)

- **GitHub handle**: `saiff7`
- **Event**: Cursor Boston × PyData Hackathon, Moderna HQ — May 13, 2026
- **Theme**: Crime areas and safety in Boston

---

## Suggested `.gitignore`

```
hand_landmarker.task
*.csv
boston_safety_map.html
boston_combined_map.html
__pycache__/
.ipynb_checkpoints/
```

Excluding the `.task` model file and generated HTML/CSV keeps the repo submission lightweight
and avoids the hackathon's 50MB notebook size rule (the model file alone can be several MB and
the raw CSVs are large).
