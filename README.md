# Table of Contents
- [1. Translational Stage Mounts](#1-translational-stage-mounts)
- [2. Integrated Lab Control & Vision System GUI](#2-integrated-lab-control--vision-system-gui)
- [3. Hydrogen Flame Draft Protection Enclosure](#3-hydrogen-flame-draft-protection-enclosure)
- [4. Project Presentations & Documentation](#4-project-presentations--documentation)

---

# 1. Translational Stage Mounts

### 1.1 Project Task & Engineering Challenge
- **Objective:** Securely mount specialized fiber holders onto translational stages to draw optical fiber under controlled tension over a hydrogen flame.
- **Constraints:** Commercial stage hardware lacked vertical offset for the desired tapering system.
- **Goal:** Design and build a custom mount that holds the fiber holders at the exact height and distance needed from both the camera and the hydrogen flame.

---

### 1.2 Design Logic & Prototyping Approach
- **Universal Dual-Hole Pattern:** Added symmetric mounting holes to the base plate so a single part design works on both the left and right sides of the setup, avoiding the need for two separate models.
- **Prototyping Strategy:** Used 3D-printed PETG and PLA to quickly test fit and clearance before making the final parts.
- **Thermal Considerations:** Set clearance distances away from the flame so the mounts do not overheat or sag during fiber drawing runs.

---

### 1.3 Iteration History & Development

#### Initial Block Prototype: [`Actuator_Support_Mod2.3mf`](./Actuator_Support_Mod2.3mf)
I'm a tiny bit embarrassed to show my first prototype, but I must in the name of science!

> **Note:** Having just a block in place made it a lot easier to figure out what I needed from it to be an efficient mount—such as mounting holes to keep it in place, two holes so I only needed to create one prototype for both opposing sides, and a flat top for the fiber holding apparatus.

| Initial Block Prototype | Thorlabs MTS Series Stage Reference |
| :---: | :---: |
| ![Actuator Support Mod2](./Actuator_Support_Mod2.png) | ![Thorlabs MTS Stage Diagram](./Thorlabs_MTS_Diagram.png) |
| *First block prototype (`Actuator_Support_Mod2.3mf`)* | *Dimension reference from Thorlabs MTS Series brushed DC motorized translational stages* |

---

#### Phase 1: Early Prototypes & Initial Fit Check
Initial spatial checks to test stage mounting hole spacing and overall base plate geometry.

| Base Plate (V1) | Prototype Fit-Check Reference |
| :---: | :---: |
| ![Base V1](Base-V1.jpeg) | ![Test Assembly](Test-Base-V1.jpeg) |
| *Initial base mounting plate* | *Prototype built to test stage mounting fit and hole alignment* |

---

#### Phase 2: Clearance Check
Testing the upper bracket fit and checking stage movement clearance.

| Top Bracket (V1) | Failed Fit Check (Side View) |
| :---: | :---: |
| ![Top V1](Top-V1.jpeg) | ![Failed Side View](Base-Top-Failed-SideView.jpeg) |
| *First top bracket geometry* | *Side view clearance check* |

- **Key Finding:** The clearance check passed, but the lid-to-base geometry did not line up. Adjustments were made to side offsets and hole counterbores for the next revision.

---

#### Phase 3: Alignment Fix & Lid Modification
Upgraded base plate design and modified lid geometry to fix alignment, accounting for the fact that the fiber holder is not symmetric across its stage pole mounting hole.

| Base Plate (V2) | Alignment Verification |
| :---: | :---: |
| ![Base V2](Base-V2.jpeg) | ![Failed Alignment](Base-Top-Failed.jpeg) |
| *Reinforced base plate V2* | *Alignment verification and clearance test* |

---

#### Phase 4: Final Production Setup
Final assembly integrated and active in the laboratory fiber tapering rig.

| Final Deployment | Overhead View | Mount Interface Detail |
| :---: | :---: | :---: |
| ![Final Assembly](Final-Product-In-Action.jpeg) | ![Top View](Final-Product-In-Action-Top-View.jpeg) | ![Untopped](Final-Product-In-Action-Untopped.jpeg) |
| *In operation over hydrogen flame* | *Overhead optical alignment check* | *Stage mounting interface* |

---

### 1.4 3D Printable Models (STL)

- **[Final Design](Final_Design.stl)**
- **[Full Base V2](Full_Base_V2.stl)**
- **[Top V2](Top_V2.stl)**
- **[Top V1](Top_V1.stl)**
- **[Full Base V1](Full_Base_V1.stl)**
- **[Base V1](Base_v1.stl)**
- **[Prototype 2](Prototype_number_2.stl)**
- **[Prototype 1](Prototype_number_1.stl)**

---

### 1.5 Summary & Key Results
- **Alignment & Versatility:** Eliminated stage binding with a dual-hole universal base plate that mounts on either side of the setup.
- **Cost & Time:** Performed physical fit checks with standard PLA instead of carbon fiber, catching geometry issues quickly and avoiding expensive trial-and-error machining.

---

# 2. Integrated Lab Control & Vision System GUI

### 2.1 Hardware Architecture & System Goals

- **Primary Objective:** Unify separate hardware peripherals (motor controllers and high-resolution camera feed) into one browser-accessible dashboard.
- **Core Functionality:** Enable real-time 1D stage translation in opposite directions, synchronized sequence routines, live video feed observation, image capture, and calibrated spatial measurements in micrometers ($\mu\text{m}$).

| System Goals | Integrated Hardware Peripherals |
| :--- | :--- |
| • **Simplified Motor Control:** Centralized axis position monitoring, homing, and safety stops. | • **2x Thorlabs Motor Controllers** (KDC101 Servo Controllers) |
| • **Unified Interface:** Integrated live camera streaming alongside dual 1D stage translation controls. | • **2x Thorlabs 1D Translation Stages** (pulling in separate directions) |
| • **Preset Camera Control:** Adjustable exposure, gain, auto-scaling, and resolution controls. | • **1x Pixelink Industrial Camera** |
| • **Direct Measurement:** Pixel-to-micrometer dimensional measurement overlay on the live feed. | • **1x Optical Microscope Assembly** |

---

### 2.2 System Architecture & Logic Map

The application uses an asynchronous HTTP API layer linking the browser dashboard to hardware-driver Python scripts.

| System Logic & Software Flow |
| :---: |
| ![User Interface Logic Map](./UI_Logic_Map.png) |
| *Frontend-to-backend communication architecture via HTTP GET/POST requests* |

#### Technical Stack Breakdown:
- **Front End:** HTML, CSS, JavaScript (Fetch API for asynchronous `GET`/`POST` requests, responsive canvas overlays for measurement calculations).
- **Back End:** Python (REST API via `main.py`), controlling physical devices through (`motor_controller.py` and `camera_controller.py`).
- **Communication:** JSON response handling for real time motor updates (positioning, idle status) and live video streaming.

---

### 2.3 System Layout & Hardware Deployment

The entire system runs on a dedicated laboratory laptop, providing direct USB interface lines to all components mounted on the optical table.

| Presentation View | Physical Laboratory Setup |
| :---: | :---: |
| ![Hardware Overview](./Hardware_OverView.png) | ![Lab Hardware Setup](./Hardware_Lab_View.png) |

---

### 2.4 User Interface & Operational Control

#### 1. Main Control Dashboard (`index.html`)
Consolidates motor operations and vision streaming into a single view for active experimentation.

| Dashboard Overview | Key Dashboard Features |
| :---: | :--- |
| ![Main Dashboard](./Dashboard_Window.jpeg) | • **Dual 1D Stage Monitoring:** Live position readout ($mm$) and status tracking (Idle / Active) for two separate 1D stages.<br>• **Independent Stage Actions:** Homing, pausing, resuming, and stopping per motor.<br>• **Global Controls:** One-click `Pause Both`, `Resume Both`, and `Stop Both`.<br>• **Automated Sequences:** Dropdown selector to execute synchronized movement routines.<br>• **Quick Capture:** Instant single-frame capture directly from the main view. |

---

#### 2. Detailed Motor Control View (`motors.html`)
Dedicated view for granular 1D stage configuration, step control, and sequence selection.

| Motor Control Interface | Key Capabilities |
| :---: | :--- |
| ![Detailed Motor Control](./Detailed_Motor_Control_Window.jpeg) | • **Stage-Specific Readouts:** Individual telemetry windows for 1D Stage 1 and 1D Stage 2.<br>• **Manual & Step Moves:** Direct step-size configuration for precision alignment.<br>• **Independent Stage Safety:** Individual Home, Pause, Resume, and Stop toggles per motor driver.<br>• **Routine Automation:** Direct access to automated drawing and translation scripts. |

---

#### 3. Specialized Camera & Dimensional Measurement View (`camera.html`)
Dedicated view for fine alignment, sensor parameter tuning, and live micro-scale measurement.

| Camera & Measurement Suite | Features & Capabilities |
| :---: | :--- |
| ![Camera Controls](./Detailed_Camera_Window.png) | • **Camera Parameter Tuning:** Manual entry for Exposure ($ms$) and Gain, alongside one-click Auto-Scale.<br>• **Resolution Control:** Selectable aspect ratios up to $5472 \times 3648$.<br>• **Micrometer Calibration Overlay:** Interactive line-drawing tool converts pixel distance ($px$) directly to micro-scale length ($\mu\text{m}$) based on selected microscope zoom magnification ($1\text{x}, 2\text{x}, 4\text{x}$).<br>• **Measurement Log & Calibration Override:** Real time history table keeping track of measured fiber dimensions with quick deletion and manual calibration test overrides. |

---

### 2.5 Software Repository & Source Files

#### **Back End (Python Server & Controllers)**
- 🐍 **[main.py](./main.py)** – Server entry point and API routes (`GET`/`POST`).
- 🐍 **[motor_controller.py](./motor_controller.py)** – Thorlabs motor translation controller.
- 🐍 **[camera_controller.py](./camera_controller.py)** – Pixelink camera capture, settings, and video feed.

#### **Front End (User Interface)**
- 📄 **[index.html](./index.html)** – Main dashboard layout.
- 📄 **[camera.html](./camera.html)** – Live video feed, camera settings, and measurement tool.
- 📄 **[motors.html](./motors.html)** – Standalone motor stage control page.
- 🎨 **[style.css](./style.css)** – UI styling and dark mode layout.

---

### 2.6 Summary & Key Accomplishments

- **Integrated Workflow:** Replaced separate, single-purpose vendor software utilities with a lightweight, browser-based control hub.
- **Direct Live Measurement:** Added a pixel-calibrated line tool to measure fiber thickness directly on the live camera feed without exporting images.
- **Synchronized Automation:** Enabled coordinated movement routines across two opposing 1D stages via backend Python scripts for repeatable fiber drawing.

---

# 3. Hydrogen Flame Draft Protection Enclosure

---

### 3.1 Problem Statement & Solution Overview

- **Problem:** Lab air currents and HVAC airflow caused the hydrogen flame to flicker, leading to uneven fiber tapers.
- **Solution:** Built a sturdy 4040 aluminum frame with corner brackets, sliding hooks, and flame-retardant curtains to block drafts while keeping easy access to the stages.

| Project Focus | Structural Features |
| :--- | :--- |
| • **Flame Stabilization:** Blocks air drafts around the hydrogen burner nozzle. | • **Sturdy Framing:** Built with 4040 aluminum rails to withstand accidental bumps and support future add-ons. |
| • **Easy Lab Access:** Curtains slide smoothly along the frame slots. | • **Corner Brackets:** Rigid $90^\circ$ joints secured with M8 T-slot nuts and bolts. |

---

### 3.2 Structural Frame, Layout & Assembly Views

| Initial Concept Sketch | Assembled Frame (Top View) | Corner Connector Detail |
| :---: | :---: | :---: |
| ![Initial Concept Sketch](./Unrevised_Sketch_View.jpeg) | ![Frame Top View](./Frame_Top_View.jpeg) | ![Corner Joint Detail](./Frame_Corner_View.jpeg) |
| *Initial structural layout and dimensioning sketch* | *Top-down perspective of assembled aluminum frame* | *Close-up of 4040 aluminum corner brackets holding frame rails* |

#### Bill of Materials & Hardware Specifications

| Component / Hardware Item | Quantity | Material / Description | Function |
| :--- | :---: | :--- | :--- |
| **4040 Aluminum Extrusion Rails (800mm)** | 6 Rails | Silver Anodized Rail ($800\text{mm}$) | Vertical and upper frame rails |
| **4040 Aluminum Extrusion Rails (700mm)** | 6 Rails | Silver Rail ($700\text{mm}$ / 27.5") | Base and cross-support rails |
| **3540 Corner Bracket Connectors** | 14 Units | Black Anodized Corner Brackets | $90^\circ$ right-angle rail joints |
| **Extrusion Sliding Hooks** | 12 Pack | Black 3030/4040 T-Slot Hooks | Sliding hooks for hanging curtains |
| **T-Slot Fasteners & Hex Bolts** | 1 Set | M8 T-Slot Nuts & Hex Screws | Hardware locking brackets into rail slots |
| **Draft Protection Curtains** | 4 Panels | Flame-Retardant Anti-Draft Vinyl | Hanging barrier blocking air currents |

---

### 3.3 Summary

- **Enhanced Flame Stability:** Isolated the hydrogen flame zone from ambient lab drafts.
- **Repeatable Fiber Tapering:** Reduced variations in drawn optical fibers caused by flicker or flame drift.
- **Sturdy & Expandable:** Built with 4040 aluminum rails solid enough to handle accidental bumps and serve as a base for mounting future lab hardware.

---

# 4. Project Presentations & Documentation

Slide decks covering the lab control GUI and optical fiber research:

- 📊 **[`web-GUI-presentation.pptx`](./web-GUI-presentation.pptx)** – Presented to the lab group to introduce the web-based instrument control system, with most of the technical walkthrough demonstrated live using the actual GUI.
- 📊 **[`TOFxWGM presentation.pptx`](./TOFxWGM%20presentation.pptx)** – An introductory 5-minute presentation covering Tapered Optical Fiber (TOF) fabrication and Whispering Gallery Mode (WGM) optical resonance research.
