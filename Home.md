# SpineForge Planner Wiki
> **Version 0.6** | [spineforge.org](https://spineforge.org) · [github.com/AkbulutBB/SpineForgePlanner](https://github.com/AkbulutBB/SpineForgePlanner)

Welcome to the SpineForge Planner user guide. This document is designed for neurosurgeons and radiologists who wish to leverage interactive DICOM-based measurements of key spinal and pelvic parameters.

---

## 1. Overview

SpineForge Planner is a standalone, open-source Python-based application enabling precise, reproducible measurement of spine alignment parameters directly on DICOM radiographs and standard image formats. It supports interactive landmark placement, real-time calculation of angles and distances, surgical planning tools, and high-quality exports for documentation and publication.

**Key measurements supported:**
- Chin-Brow Vertical Angle (CBVA)
- C2–C7 Lordosis & Sagittal Vertical Axis (SVA)
- T1 Slope
- Lumbar Lordosis (L1–S1)
- Sacral Slope
- Pelvic Tilt & Pelvic Incidence
- Global SVA (C7 to S1)
- PI-LL (Pelvic Incidence minus Lumbar Lordosis)

**Additional features:**
- Interactive surgical planning with pedicle screws, interbody cages, and corpectomy devices
- Interbody cage planning for ALIF, TLIF, and LLIF constructs
- Rod placement simulation and osteotomy planning with integrated cage visualization
- Real-time measurement updates with surgical simulation
- Manual image calibration for non-DICOM formats
- Multiple image format support (DICOM, JPEG, PNG)
- Measurement export to clipboard

---

## 2. System Requirements

**Minimum Hardware Requirements:**
- Personal computer (Windows, macOS, or Linux)
- 4 GB RAM (8 GB recommended for large DICOM files)
- 1.5 GHz CPU or better
- 500 MB free disk space
- Mouse or trackball
- Monitor with minimum resolution of 1024×768 (1920×1080 recommended)

**Software Requirements:**
- Python 3.7 or newer
- Required Python packages:
  - `tkinter` (usually included with Python)
  - `pydicom` (for DICOM file handling)
  - `numpy` (for numerical computations)
  - `PIL/Pillow` (for image processing)
  - `scipy` (for interpolation functions)
  - `numpy-stl` (for STL mesh operations)
  - `pyperclip` (for clipboard functionality)

**Operating System Support:**
- Windows 7 or newer
- macOS 10.12 or newer
- Linux (Ubuntu 18.04+ or equivalent)

---

## 3. Installation

### Windows (Recommended — Executable Version)

**Easy Installation — No Setup Required:**

1. Download the SpineForge Planner executable (`.exe`) file.
2. Double-click the executable to launch immediately.
3. **Security note:** Windows Defender or antivirus software may display a warning on first launch due to the absence of a paid code-signing certificate. This is a false positive. Click **"More info"** → **"Run anyway"**, or add an exception in your antivirus software.

**Alternative — Manual Python Setup for Windows:**

1. Download and install Python 3.7+ from [python.org](https://python.org).
2. Open Command Prompt as administrator.
3. Install required dependencies:
```cmd
pip install pydicom numpy pillow scipy numpy-stl pyperclip
```
4. Download SpineForge Planner source files to a folder.
5. Run the application:
```cmd
python SFP-Ver0.6.py
```

---

### macOS Installation

1. Install Python 3 via Homebrew (recommended):
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install python
```
2. Install required dependencies:
```bash
pip3 install pydicom numpy pillow scipy numpy-stl pyperclip
```
3. Install additional macOS screenshot support:
```bash
pip3 install pyscreenshot
```
4. Run the application:
```bash
python3 SFP-Ver0.6.py
```

---

### Linux Installation

**Ubuntu/Debian:**
```bash
sudo apt update && sudo apt install python3 python3-pip python3-tk
pip3 install pydicom numpy pillow scipy numpy-stl pyperclip
python3 SFP-Ver0.6.py
```

**Fedora/Red Hat:**
```bash
sudo dnf install python3 python3-pip python3-tkinter
pip3 install --user pydicom numpy pillow scipy numpy-stl pyperclip
python3 SFP-Ver0.6.py
```

**Arch Linux:**
```bash
sudo pacman -S python python-pip tk
pip install pydicom numpy pillow scipy numpy-stl pyperclip
python SFP-Ver0.6.py
```

---

### Verification

After installation, launch SpineForge Planner and confirm that the main interface loads with left and right sidebars and that measurement tools are accessible in the right sidebar tabs.

### Troubleshooting Installation Issues

| Issue | Solution |
|-------|----------|
| `tkinter not found` | Install `python3-tk` on Linux |
| `Permission denied` | Use `pip3 install --user` instead of a system-wide install |
| `Module not found` | Ensure the same Python version is used for both installation and execution |
| macOS screenshot issues | Install `pyscreenshot` as shown above |

---

## 4. Getting Started

### First Launch

1. Launch SpineForge Planner using your preferred method.
2. The application opens with: a central canvas area, left sidebar (image controls and calibration), right sidebar (measurement tabs and results), and a status bar.

### Loading Your First Image

1. Click **"Load Image"** in the left toolbar.
2. Select a supported file format: DICOM (`.dcm`), JPEG (`.jpg`, `.jpeg`), or PNG (`.png`).
3. For DICOM files, pixel spacing is extracted automatically. For other formats, manual calibration is required.

### Image Calibration (Non-DICOM Files)

1. Click **"Calibrate Image"** in the left sidebar.
2. Click two points on the image over a known reference distance (e.g., vertebral body height).
3. Enter the actual distance in the dialog box. The image is now calibrated for accurate measurements.

---

## 5. Basic Navigation and Controls

### Image Manipulation

| Action | Control |
|--------|---------|
| Zoom | Mouse wheel or zoom slider |
| Pan | Middle mouse button + drag |
| Flip | Horizontal/vertical flip buttons |
| Brightness/Contrast | Adjustment sliders in left sidebar |
| Reset view | Reset button in left sidebar |

### Measurement Text Size

- Adjust label size using the slider in the left sidebar (range: 8–16 pixels).
- A separate, non-adjustable control is available for landmark labels.

---

## 6. Measurement Workflow

### Landmark Placement System

**Cervical landmarks:**
- `Chin`, `Brow` (for CBVA)
- `C2_ant`, `C2_post` (C2 vertebral body)
- `C7_ant`, `C7_post` (C7 vertebral body)
- `T1_ant`, `T1_post` (T1 vertebral body)

**Lumbar/Pelvic landmarks:**
- `L1_ant`, `L1_post` (L1 vertebral body)
- `S1_ant`, `S1_post` (S1 vertebral body)
- `LFH_edge1`, `LFH_edge2` (left femoral head edges)
- `RFH_edge1`, `RFH_edge2` (right femoral head edges)

### Step-by-Step Measurement Process

1. Load and calibrate your image.
2. Select a landmark from the **Landmarks** tab in the right sidebar.
3. Click on the image to place the landmark.
4. Repeat for all required landmarks.
5. View real-time calculations in the **Measurements** tab.
6. Fine-tune landmark positions by clicking and dragging.
7. Export results to clipboard for documentation.

### Supported Measurements

| Measurement | Required Landmarks |
|-------------|-------------------|
| CBVA | Chin, Brow |
| C2–C7 Lordosis | C2 and C7 ant/post |
| C2–C7 SVA | C2 and C7 posterior |
| T1 Slope | T1 ant/post |
| Lumbar Lordosis | L1 and S1 ant/post |
| Sacral Slope | S1 ant/post |
| Pelvic Tilt & Pelvic Incidence | Femoral heads, S1 |
| Global SVA | C7 posterior, S1 posterior |

---

## 7. Advanced Features

### Surgical Planning Tools

#### Pedicle Screw Placement
- Access via **Implants → Pedicle Screws** tab.
- Set screw dimensions (diameter: 4–8 mm; length: 25–80 mm).
- `Ctrl+Click` to place screws; drag to reposition.

#### Interbody Cage Planning
- Access via **Implants → Interbody Cage** tab.
- Supports **ALIF**, **TLIF**, and **LLIF** construct configurations.
- Configurable width, height, and depth for each cage.
- `Alt+Click` to place cages; `Shift+Click` to select and resize.
- Cage position and orientation update in real time relative to the target level.

#### Corpectomy Cage Planning
- Access via **Implants → Corpectomy Cage** tab.
- Multiple size options to accommodate different anatomical requirements.
- Same placement controls as interbody cages.

#### Rod Simulation
- Set rod diameter and material properties.
- Visual rod path simulation between placed screws.
- Real-time rod length calculation.

#### Osteotomy Planning
- Define osteotomy angles and locations on the image.
- Visual wedge representation of the planned correction.
- **Integrated cage visualization:** place an interbody cage within the osteotomy site to simulate the corrected segment with the implant in situ.
- Measurement parameters update automatically to reflect the planned correction.

### Measurement Label Management

- **Right-click and drag** any measurement label to reposition it.
- Labels maintain connection lines to their anatomical anchor points.
- Custom label positions are preserved during image manipulation.
- Color-coded labels correspond to measurement categories.

---

## 8. Export and Documentation

### Clipboard Export

- Click **"Copy Measurements to Clipboard"** to export all current measurements.
- Data is exported in tab-delimited format, suitable for direct paste into spreadsheets.
- Output includes measurement names and values with units.

### Visual Documentation

- Use the screenshot function to capture fully annotated images.
- All measurements, landmarks, and surgical planning elements are preserved in the output.
- High-quality output suitable for presentations and publications.

---

## 9. Tips and Best Practices

### For Accurate Measurements

1. Use high-resolution, standing lateral spine radiographs.
2. Ensure correct patient positioning: erect standing lateral views are preferred.
3. Apply thorough anatomical knowledge to ensure consistent landmark placement.
4. Always calibrate non-DICOM images with a known reference distance.
5. Double-check landmark placement before accepting measurements.

### Workflow Optimization

1. Start with major anatomical landmarks (femoral heads, vertebral bodies) before secondary points.
2. Develop and adhere to a standardized landmark placement protocol.
3. Capture screenshots at key workflow stages for documentation.
4. Compare results against established normative values as a sanity check.

### Troubleshooting Common Issues

| Issue | Solution |
|-------|----------|
| "Please calibrate the image" warning | Manual calibration required for non-DICOM files |
| Inaccurate measurements | Verify landmark placement and image calibration |
| Performance issues | Close background applications when working with large DICOM files |
| Display problems | Check screen resolution and application zoom level |

---

## 10. Keyboard Shortcuts and Hotkeys

| Shortcut | Action |
|----------|--------|
| Mouse Wheel | Zoom in/out |
| Middle Mouse + Drag | Pan image |
| `Ctrl + Click` | Place/move pedicle screws |
| `Alt + Click` | Place/move interbody cages |
| `Shift + Click` | Select cage for resizing |
| `Right Click + Drag` | Move measurement labels |
| `Ctrl + Alt + Click` | Move entire measurement group |

---

## 11. Version History and Updates

### Version 0.6 *(Current)*

- **Interbody cage planning:** place and visualize interbody cages at target levels for ALIF, TLIF, and LLIF constructs.
- **Osteotomy cage support:** cage placement is now integrated into the osteotomy simulation module, enabling visualization of the corrected segment with implant in situ.

### Version 0.4

- Enhanced landmark placement system with visual feedback.
- Comprehensive surgical planning tools (pedicle screws, cages, rods).
- Real-time measurement calculations.
- Improved image handling and calibration.
- Label positioning and connection line management.
- Multiple measurement parameter support.
- Cross-platform compatibility improvements.

### Planned Future Features

- Database integration for patient management.
- Template system for common measurement sets.
- Batch processing capabilities.
- Advanced reporting features.
- Integration with PACS systems.

---

## 12. Support and Contributing

SpineForge Planner is an open-source project developed as a free alternative to commercial spine measurement software.

**For support:**
- Consult this documentation for common issues and usage guidance.
- Review the source code for technical details.
- Submit issues and feature requests through the project repository.

**Contributing:**
- Contributions from the spine surgery and software development communities are welcome.
- Priority areas include measurement accuracy, user interface improvements, and additional surgical planning tools.

---

*SpineForge Planner v0.6 · spineforge.org · github.com/AkbulutBB/SpineForgePlanner*
