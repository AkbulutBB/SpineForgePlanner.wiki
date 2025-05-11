# SpineForge Planner Wiki

Welcome to the SpineForge Planner user guide. This document is designed for neurosurgeons and radiologists who wish to leverage interactive DICOM-based measurements of key spinal and pelvic parameters. Follow each section to install, launch, and operate the tool effectively.

---

## 1. Overview

SpineForge Planner is a standalone application enabling precise, reproducible measurement of spine alignment parameters directly on DICOM radiographs. It supports interactive landmark placement, on‑the‑fly calculation of angles and distances, and high‑quality exports for documentation and publication.

**Key measurements:**

* Chin‑Brow Vertical Angle (CBVA)
* C2–C7 Lordosis & Sagittal Vertical Axis (SVA)
* T1 Slope
* Lumbar Lordosis (L1–L5)
* Sacral Slope
* Pelvic Tilt & Pelvic Incidence
* Global SVA (C7 to S1)

---

## 2. Prerequisites

* **Operating System:** Windows 7+, macOS, or Linux
* **Python:** 3.10+
* **Dependencies:**

  * `tkinter` (standard GUI)
  * `pydicom` (DICOM parsing)
  * `numpy` (numeric calculations)
  * `Pillow` (image operations)
  * `pyperclip` (clipboard support)
  * Windows only: `ctypes` & `wintypes` for GDI screenshot

Install dependencies via:

```bash
pip install pydicom numpy Pillow pyperclip
```

---

## 3. Installation & Launch

### Windows (Standalone EXE)

1. **Download** the latest `SpineForgePlanner.exe` from the releases page.
2. **Run** the executable directly—no Python installation required.

### Linux & macOS (Python Setup)

1. Ensure Python 3.10+ is installed.
2. Install dependencies:

   ```bash
   pip install pydicom numpy Pillow pyperclip
   ```
3. **Run**:

   ```bash
   python SpineForgePlanner.py
   ```
4. (Linux/macOS) Make executable if desired:

   ```bash
   chmod +x SpineForgePlanner.py
   ```
5. Launch by double-clicking or via terminal:

   ```bash
   ./SpineForgePlanner.py
   ```

---

## 4. UI Layout

### 4.1 Sidebar (Controls & Status)

* **Load DICOM:** Select and load a `.dcm` file.
* **Save Screenshot:** Export a high‑resolution PNG snapshot (600 dpi).
* **Copy Results:** Copy all current measurements to clipboard.
* **Contrast Slider:** Adjust image contrast in real time.
* **Enable Draggable Labels:** Toggle manual repositioning of measurement labels.
* **Measurement Size Slider:** Change label font size (8–16 pt).
* **Status Label:** Briefly displays "Copied." or "Saved." after each action.

### 4.2 Main Canvas

* **Left click:** Place the currently selected landmark.
* **Mouse wheel / Scroll up-down:** Zoom in/out centered on cursor.
* **Middle button drag:** Pan the image.
* **Right click + drag:** Move individual measurement labels when enabled.

---

## 5. Workflow

1. **Load an image**: Click **Load DICOM**, choose file. Pixel spacing is auto‑detected.
2. **Adjust view**: Use the contrast slider, zoom, and pan to frame your region of interest.
3. **Select a landmark**: Click one of the buttons (e.g., "C7 Ant").
4. **Place landmark**: Left‑click on the corresponding vertebral corner or anatomical point.
5. **Repeat**: Continue selecting and placing until all required landmarks are set.
6. **Review measurements**: Values appear instantly in the sidebar under "Measurements."
7. **Fine‑tune label positions**: Enable draggable labels and adjust for clarity.
8. **Export**:

   * Copy to clipboard → click **Copy Results** ("Copied." appears).
   * Save image → click **Save Screenshot** ("Saved." appears).

---

## 6. Measurement Descriptions

* **CBVA**: Angle between chin‑brow line and vertical (gaze analysis).
* **C2–C7 Lordosis**: Curvature of cervical spine between C2 and C7 endplates.
* **C2–C7 SVA**: Horizontal offset between C2 and C7 posterior landmarks.
* **T1 Slope**: Angle of T1 superior endplate relative to horizontal.
* **Lumbar Lordosis**: Curvature between L1 and L5 endplates.
* **Sacral Slope**: Angle of S1 endplate relative to horizontal.
* **Pelvic Tilt**: Angle between femoral head–sacral midpoint line and vertical.
* **Pelvic Incidence**: Anatomical PI calculated via vector between hip and sacral endplate.
* **Global SVA**: Horizontal distance from C7 plumbline to S1 posterior landmark.

Example Image:
![WhatsApp Image 2025-05-11 at 11 43 30](https://github.com/user-attachments/assets/7dbf44ea-9244-45cc-9470-5a2d8e9bd3af)

---

## 7. Tips & Troubleshooting

* **Missing pixel spacing**: A warning appears and defaults to 1 mm/pixel—verify accuracy.
* **Zoom jitter**: Ensure mouse wheel focus on canvas; click inside before scrolling.
* **Label overlap**: Drag labels outward, then fine‑tune connecting lines.
* **Slow screenshot**: On large images, allow a few seconds for GDI capture.
* **Script errors**: Confirm Python version and correct installation of libraries.

---

## 8. Support & Contribution

* Report issues or request features via the project’s GitHub.
* Contributions welcome: fork the repo, submit pull requests with tests.
* Cite appropriately when using in publications.

---

*SpineForge Planner* is released under an open‑source license. Tailored for neurosurgical workflow integration, it streamlines image‑based measurements and documentation in both clinical and research settings.
