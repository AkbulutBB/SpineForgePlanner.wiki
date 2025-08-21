# SpineForge Planner Wiki - Version 0.4
Welcome to the SpineForge Planner user guide. This document is designed for neurosurgeons and radiologists who wish to leverage interactive DICOM-based measurements of key spinal and pelvic parameters. Follow each section to install, launch, and operate the tool effectively.

---

## 1. Overview
SpineForge Planner is a standalone Python-based application enabling precise, reproducible measurement of spine alignment parameters directly on DICOM radiographs and standard image formats. It supports interactive landmark placement, real-time calculation of angles and distances, surgical planning tools, and high-quality exports for documentation and publication.

**Key measurements supported:**
* Chin‐Brow Vertical Angle (CBVA)
* C2–C7 Lordosis & Sagittal Vertical Axis (SVA) 
* T1 Slope
* Lumbar Lordosis (L1–S1)
* Sacral Slope
* Pelvic Tilt & Pelvic Incidence
* Global SVA (C7 to S1)
* PI-LL (Pelvic Incidence minus Lumbar Lordosis)

**Additional features:**
* Interactive surgical planning with pedicle screws, interbody cages, and corpectomy devices
* Rod placement simulation and osteotomy planning
* Real-time measurement updates with surgical simulation
* Manual image calibration for non-DICOM formats
* Multiple image format support (DICOM, JPEG, PNG)
* Measurement export to clipboard

---

## 2. System Requirements

**Minimum Hardware Requirements:**
* Personal Computer (Windows, macOS, or Linux)
* 4 GB RAM (recommended 8 GB for large DICOM files)
* 1.5 GHz CPU or better
* 500 MB free disk space
* Mouse or trackball
* Monitor with minimum resolution of 1024x768 (1920x1080 recommended)

**Software Requirements:**
* Python 3.7 or newer
* Required Python packages:
  - tkinter (usually included with Python)
  - pydicom (for DICOM file handling)
  - numpy (for numerical computations)
  - PIL/Pillow (for image processing)
  - scipy (for interpolation functions)
  - numpy-stl (for STL mesh operations)
  - pyperclip (for clipboard functionality)

**Operating System Support:**
* Windows 7 or newer
* macOS 10.12 or newer
* Linux (Ubuntu 18.04+ or equivalent)

---

## 3. Installation

### Windows (Recommended - Executable Version)

**Easy Installation - No Setup Required:**
1. Download the SpineForge Planner executable (.exe) file
2. Double-click the executable to launch immediately
3. **Important Security Note:** Due to budget constraints, we cannot afford the exorbitant fees for code signing certificates from Microsoft. Windows Defender or other antivirus software may display a warning when you first run the application.
4. **This is a false positive** - the software is completely safe. To run the application:
   - Click "More info" on the Windows Defender popup
   - Click "Run anyway" 
   - You may need to add an exception in your antivirus software

**Alternative - Manual Python Setup for Windows:**
If you prefer to run from source code or want to modify the application:

1. **Download and install Python 3.7+ from python.org**
2. **Open Command Prompt as administrator**
3. **Install required dependencies:**
```cmd
pip install pydicom numpy pillow scipy numpy-stl pyperclip
```
4. **Download SpineForge Planner source files to a folder**
5. **Run the application:**
```cmd
python SFP-Ver0.4.py
```

### macOS Installation

**System Requirements:**
* macOS 10.12 or newer
* Python 3.7+ 
* Required Python packages (listed below)

**Installation Steps:**
1. **Install Python 3** (Homebrew method recommended):
```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Install Python
brew install python
```

2. **Install required dependencies:**
```bash
pip3 install pydicom numpy pillow scipy numpy-stl pyperclip
```

3. **Install additional macOS screenshot support:**
```bash
pip3 install pyscreenshot
```

4. **Download SpineForge Planner source files**

5. **Run the application:**
```bash
python3 SFP-Ver0.4.py
```

**Alternative macOS Installation (using system Python):**
If you prefer to use the system Python:
```bash
# Use python3 that comes with macOS
pip3 install --user pydicom numpy pillow scipy numpy-stl pyperclip pyscreenshot
python3 SFP-Ver0.4.py
```

### Linux Installation

**System Requirements:**
* Linux distribution (Ubuntu 18.04+, Fedora 30+, or equivalent)
* Python 3.7+
* Tkinter (usually requires separate installation on Linux)

**For Ubuntu/Debian-based systems:**
1. **Update package manager and install Python:**
```bash
sudo apt update
sudo apt install python3 python3-pip python3-tk
```

2. **Install required Python dependencies:**
```bash
pip3 install pydicom numpy pillow scipy numpy-stl pyperclip
```

3. **Download SpineForge Planner source files**

4. **Run the application:**
```bash
python3 SFP-Ver0.4.py
```

**For Fedora/Red Hat-based systems:**
1. **Install Python and dependencies:**
```bash
sudo dnf install python3 python3-pip python3-tkinter
```

2. **Install Python packages:**
```bash
pip3 install --user pydicom numpy pillow scipy numpy-stl pyperclip
```

3. **Run the application:**
```bash
python3 SFP-Ver0.4.py
```

**For Arch Linux:**
1. **Install dependencies:**
```bash
sudo pacman -S python python-pip tk
```

2. **Install Python packages:**
```bash
pip install pydicom numpy pillow scipy numpy-stl pyperclip
```

3. **Run the application:**
```bash
python SFP-Ver0.4.py
```

### Verification of Installation
After installation on any platform, verify everything is working:
1. Launch SpineForge Planner
2. You should see the main interface with left and right sidebars
3. Try loading a sample DICOM or image file
4. Check that measurement tools are accessible in the right sidebar tabs

### Troubleshooting Installation Issues
**Common issues and solutions:**
- **"tkinter not found":** Install python3-tk package on Linux
- **"Permission denied":** Use `pip3 install --user` instead of system-wide installation
- **"Module not found":** Ensure you're using the same Python version for both installation and execution (python3 vs python)
- **macOS screenshot issues:** Install pyscreenshot package as shown above

---

## 4. Getting Started

### First Launch
1. Launch SpineForge Planner using your preferred method above
2. The application opens with the main interface showing:
   - Central canvas area for image display
   - Left sidebar with image controls and calibration tools
   - Right sidebar with measurement tabs and results
   - Status bar at bottom

### Loading Your First Image
1. Click **"Load Image"** in the left toolbar
2. Select supported file formats:
   - DICOM files (.dcm)
   - JPEG files (.jpg, .jpeg)
   - PNG files (.png)
3. For DICOM files: pixel spacing is automatically extracted
4. For other formats: manual calibration will be required

### Image Calibration (Non-DICOM files)
1. Click **"Calibrate Image"** in the left sidebar
2. Click two points on the image over a known distance (e.g., vertebral body height)
3. Enter the actual distance in the dialog box
4. The image is now calibrated for accurate measurements

---

## 5. Basic Navigation and Controls

### Image Manipulation
* **Zoom:** Mouse wheel or zoom slider in left sidebar
* **Pan:** Middle mouse button + drag, or use pan controls
* **Flip:** Horizontal/vertical flip buttons for image orientation
* **Brightness/Contrast:** Adjustment sliders in left sidebar
* **Reset:** Return to original view settings

### Measurement Text Size
* Adjust measurement label size using the slider in the left sidebar
* Range: 8-16 pixels for optimal readability
* Separate control for landmark labels (smaller, non-adjustable)

---

## 6. Measurement Workflow

### Landmark Placement System
SpineForge Planner uses an anatomical landmark system for consistent measurements:

**Cervical Landmarks:**
- Chin, Brow (for CBVA)
- C2_ant, C2_post (C2 vertebral body)
- C7_ant, C7_post (C7 vertebral body)
- T1_ant, T1_post (T1 vertebral body)

**Lumbar/Pelvic Landmarks:**
- L1_ant, L1_post (L1 vertebral body)
- S1_ant, S1_post (S1 vertebral body)
- LFH_edge1, LFH_edge2 (Left femoral head edges)
- RFH_edge1, RFH_edge2 (Right femoral head edges)

### Step-by-Step Measurement Process
1. **Load and calibrate your image**
2. **Select landmark from the Landmarks tab** in right sidebar
3. **Click on the image** to place the landmark
4. **Repeat for all required landmarks** for your desired measurements
5. **View real-time calculations** in the Measurements tab
6. **Fine-tune landmark positions** by clicking and dragging
7. **Export results** to clipboard for documentation

### Supported Measurements
The software automatically calculates measurements based on placed landmarks:

- **CBVA:** Calculated when chin and brow landmarks are placed
- **C2-C7 Lordosis:** Requires C2 and C7 anterior/posterior landmarks
- **C2-C7 SVA:** Distance between C2 and C7 posterior landmarks
- **T1 Slope:** Angle of T1 superior endplate to horizontal
- **Lumbar Lordosis:** Angle between L1 and S1 endplates
- **Sacral Slope:** Angle of S1 superior endplate to horizontal
- **Pelvic Parameters:** Calculated using femoral heads and S1 landmarks
- **Global SVA:** Overall sagittal balance measurement

---

## 7. Advanced Features

### Surgical Planning Tools
**Pedicle Screw Placement:**
- Access via Implants → Pedicle Screws tab
- Set screw dimensions (diameter: 4-8mm, length: 25-80mm)
- Ctrl+Click to place screws on image
- Drag to reposition after placement

**Interbody Cage Simulation:**
- Access via Implants → Interbody Cage tab
- Configurable width, height, and depth
- Alt+Click to place cages
- Shift+Click to select and resize

**Corpectomy Cage Planning:**
- Access via Implants → Corpectomy Cage tab
- Multiple size options for different anatomical needs
- Same placement controls as interbody cages

**Rod Simulation:**
- Set rod diameter and material properties
- Visual rod path simulation between placed screws
- Real-time length calculation

**Osteotomy Planning:**
- Define osteotomy angles and locations
- Visual wedge representation
- Integration with measurement updates

### Measurement Label Management
- **Right-click and drag** any measurement label to reposition
- Labels maintain connection lines to their anatomical anchor points
- Custom positioning is preserved during image manipulation
- Color-coded labels match measurement categories

---

## 8. Export and Documentation

### Clipboard Export
- Click **"Copy Measurements to Clipboard"** to export all current measurements
- Data is exported in tab-delimited format suitable for spreadsheets
- Includes measurement names and values with units

### Visual Documentation
- Use screenshot functionality to capture annotated images
- All measurements, landmarks, and surgical planning elements are preserved
- High-quality output suitable for presentations and publications

---

## 9. Tips and Best Practices

### For Accurate Measurements
1. **Proper image quality:** Use high-resolution lateral spine X-rays
2. **Correct patient positioning:** Standing lateral radiographs preferred
3. **Anatomical knowledge:** Understand landmark anatomy for consistent placement
4. **Image calibration:** Always calibrate non-DICOM images with known references
5. **Landmark verification:** Double-check landmark placement before relying on measurements

### Workflow Optimization
1. **Start with key landmarks:** Place major anatomical points first (femoral heads, vertebral bodies)
2. **Use consistent technique:** Develop a standardized approach for landmark placement
3. **Save frequently:** Consider taking screenshots of your work at key stages
4. **Check measurements:** Compare results with expected normal values

### Troubleshooting Common Issues
- **"Please calibrate the image" warning:** Manual calibration required for non-DICOM files
- **Inaccurate measurements:** Verify landmark placement and image calibration
- **Performance issues:** Close other applications if working with large DICOM files
- **Display problems:** Check screen resolution and zoom levels

---

## 10. Keyboard Shortcuts and Hotkeys

* **Mouse Wheel:** Zoom in/out
* **Middle Mouse + Drag:** Pan image
* **Ctrl + Click:** Place/move pedicle screws
* **Alt + Click:** Place/move interbody cages  
* **Shift + Click:** Select cage for resizing
* **Right Click + Drag:** Move measurement labels
* **Ctrl + Alt + Click:** Move entire measurements

---

## 11. Version History and Updates

**Version 0.4 Features:**
- Enhanced landmark placement system with visual feedback
- Comprehensive surgical planning tools (screws, cages, rods)
- Real-time measurement calculations
- Improved image handling and calibration
- Label positioning and connection line management
- Multiple measurement parameter support
- Cross-platform compatibility improvements

**Planned Future Features:**
- Database integration for patient management
- Template system for common measurement sets
- Batch processing capabilities
- Advanced reporting features
- Integration with PACS systems

---

## 12. Support and Contributing

SpineForge Planner is an open-source project designed as a free alternative to commercial spine measurement software. 

**For Support:**
- Check this documentation for common issues
- Review the source code for technical details
- Submit issues and feature requests through the project repository

**Contributing:**
- The project welcomes contributions from the spine surgery and software development communities
- Focus areas include measurement accuracy, user interface improvements, and additional surgical planning tools

---

*This documentation is for SpineForge Planner Version 0.4. For the most current information and updates, please refer to the project repository.*