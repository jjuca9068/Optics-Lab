# Table of Contents
- [Translational Stage Mounts](#translational-stage-mounts)
- [Integrated Lab Control & Vision System GUI](#integrated-lab-control--vision-system-gui)
- [Hydrogen Flame Draft Protection Enclosure](#hydrogen-flame-draft-protection-enclosure)
- [Project Presentations & Documentation](#project-presentations--documentation)

---

# Translational Stage Mounts

### Project Task 
- **Objective:** Securely mount specialized fiber holders onto translational stages to draw optical fiber under controlled tension over a hydrogen flame.
- **Constraints:** Commercial stage hardware lacked vertical offset for the desired tapering system.

---

### Prototyping Approach

- **Prototyping Strategy:** Used 3D printed PLA to test fit and clearance before making the final parts.
- **Thermal Considerations:** Product must be heat resistant (carbon fiber).

---

### Iteration History & Development

#### Initial Block Prototype: [`Actuator_Support_Mod2.3mf`](./Actuator_Support_Mod2.3mf)
I'm a tiny bit embarrassed to show my first prototype, but I must in the name of science!

> **Note:** Having just a block in place made it a lot easier to figure out what I needed from it to be an efficient mount—obviously mounting holes to keep it in place, two holes so I only needed to create one prototype for both opposing sides, and a flat top for the fiber holding apparatus.

| Initial Block Prototype | Thorlabs MTS Series Stage Reference |
| :---: | :---: |
| ![Actuator Support Mod2](./Actuator_Support_Mod2.png) | ![Thorlabs MTS Stage Diagram](./Thorlabs_MTS_Diagram.jpg) |
| *First block prototype (`Actuator_Support_Mod2.3mf` — couldn't find the physical prototype)* | *Dimension reference from Thorlabs* |

---

#### Early Prototypes 
At this point I had a general idea of what I needed: mounting holes, a hole for the vertical pole attached to the stage, a sturdy flat surface for the fiber mount to rest on, and a material-efficient design.
The material efficiency requirement clashed with the first block prototype, so my solution was a two-piece design: a thicker mounted base and a lighter flat top.
To keep the top stable, I included thick walls on the bottom piece with holes that mirrored extrusions on the top piece.

| Just the base plate to test correct geometry | Full Bottom Piece |
| :---: | :---: |
| ![Test Assembly](Test-Base-V1.jpeg) | ![Base V1](Base-V1.jpeg) |
| *Built to test stage mounting fit and hole alignment* | *Design includes counterbore for mounting screws* |

---

#### Top-Bottom Pairing Check
Testing the top and bottom alignment.

| Top Bracket (V1) | Failed Fit Check (Side View) |
| :---: | :---: |
| ![Top V1](Top-V1.jpeg) | ![Failed Side View](Base-Top-Failed-SideView.jpeg) |
| *First top* | *Side view clearance check* |

- **Finding:** Lid-to-base geometry did not line up. Adjusted the position of the middle extrusion.
- Connecting piece sizes needed added clearance.

---

#### Top-Bottom Improvements
Upgraded base design and modified lid geometry and hole positions, accounting for the fact that the fiber holder is not symmetric across the stage pole mounting hole.

| Base Plate (V2) | Alignment Verification |
| :---: | :---: |
| ![Base V2](Base-V2.jpeg) | ![Failed Alignment](Base-Top-Failed.jpeg) |
| *Includes second hole for a single universal design across both opposing stages and slightly larger holes than the extrusions on the top* | *Alignment verification* |

---

#### Final Production Setup
Final assembly integrated and active in the laboratory fiber tapering rig (printed in ABS-CF).

| Final Deployment | Overhead View | Mount Interface Detail |
| :---: | :---: | :---: |
| ![Final Assembly](Final-Product-In-Action.jpeg) | ![Top View](Final-Product-In-Action-Top-View.jpeg) | ![Untopped](Final-Product-In-Action-Untopped.jpeg) |
| *In operation over hydrogen flame* | *Overhead* | *Exposed Base* |

---

### STL Files

- **[Final Design](Final_Design.stl)**
- **[Full Base V2](Full_Base_V2.stl)**
- **[Top V2](Top_V2.stl)**
- **[Top V1](Top_V1.stl)**
- **[Full Base V1](Full_Base_V1.stl)**
- **[Base V1](Base_v1.stl)**
- **[Prototype 2](Prototype_number_2.stl)**
- **[Prototype 1](Prototype_number_1.stl)**

---

### Summary
- **Alignment & Versatility:** Eliminated stage binding with a dual-hole universal base plate that mounts on either side of the setup.
- **Cost & Time:** Performed physical fit checks with standard PLA instead of carbon fiber, catching geometry issues quickly and avoiding expensive trial-and-error printing.

---

# Integrated Lab Control & Vision System GUI

### Project Task
- **Objective:** Combine the motor controllers and microscope camera into one browser-based dashboard so I didn't have to bounce between separate vendor programs.
- **Constraints:** Needed live control of two opposing 1D stages, a live camera feed, image capture, and a way to measure fiber diameter in micrometers ($\mu\text{m}$) directly on screen.

---

### Approach

> **Note:** This was my first time programming in Python. I already have a good understanding and experience with C++, so the core ideas—classes, threading, and state tracking—were the same, but I used AI to help with a lot of the Python syntax and web boilerplate.

- **Hardware Used:** 2x Thorlabs KDC101 Servo Controllers, 2x Thorlabs 1D Translation Stages (pulling in opposite directions), 1x Pixelink Industrial Camera, and 1x Optical Microscope Assembly.
- **How It's Built:** An HTML/CSS/JS frontend sends HTTP GET, POST, and DELETE requests to a Python backend (FastAPI) that wraps the camera and motor drivers. Everything runs locally on a lab laptop plugged straight into the optical table over USB.

---

### System Layout & Hardware

#### Logic Map & Physical Setup
Mapping out how the browser talks to the Python scripts and how everything sits on the table.

| System Logic & Software Flow | Presentation View | Physical Lab Setup |
| :---: | :---: | :---: |
| ![User Interface Logic Map](./UI_Logic_Map.png) | ![Hardware Overview](./Hardware_OverView.png) | ![Lab Hardware Setup](./Hardware_Lab_View.png) |
| *Browser-to-Python communication flow* | *Hardware layout overview* | *Actual USB setup on the optical table* |

---

### Interface Views

#### Main Dashboard ([index.html](./index.html))
My main screen for running experiments—puts the live camera feed and basic motor controls side by side.

| Dashboard Overview | Key Features |
| :---: | :--- |
| ![Main Dashboard](./Dashboard_Window.jpeg) | • Live position (mm) and Idle/Active status for both 1D stages<br>• Per-motor Home, Pause, Resume, Stop<br>• Global Pause Both, Resume Both, Stop Both<br>• Sequence dropdown and quick frame capture |

---

#### Motor Control View ([motors.html](./motors.html))
Separate page for dialing in stage positions, stepping, and running saved routines.

| Motor Control Interface | Key Features |
| :---: | :--- |
| ![Detailed Motor Control](./Detailed_Motor_Control_Window.jpeg) | • Individual telemetry for Stage 1 and Stage 2<br>• Direct step-size moves for alignment<br>• Independent Home, Pause, Resume, Stop controls<br>• Automated pull sequence selector |

---

#### Camera & Measurement View ([camera.html](./camera.html))
Separate page for tweaking camera settings and measuring fiber thickness live.

| Camera & Measurement Suite | Key Features |
| :---: | :--- |
| ![Camera Controls](./Detailed_Camera_Window.png) | • Manual Exposure (ms), Gain, and Auto-Scale<br>• Resolution presets up to 5472 x 3648<br>• Line-drawing overlay converting pixels (px) to $\mu\text{m}$ for 1x, 2x, 4x zoom<br>• Measurement history table with deletion and manual calibration override |

---

### Source Files

- **[camera_controller.py](./camera_controller.py)**
  - Declares the CameraController class to manage the PixeLINK camera (with a mock fallback mode if the hardware isn't connected).
  - Contains methods for grabbing JPEG frames (get_frame_jpeg), adjusting exposure, gain, and centered resolution (set_exposure, set_gain, set_resolution), and automatically balancing brightness (auto_scale).
  - Uses a thread lock so simultaneous requests don't collide.

- **[motor_controller.py](./motor_controller.py)**
  - Declares the MotorController class and the Z8_COUNTS_PER_MM (34304) scaling constant for the Thorlabs stages.
  - Contains methods for homing (home, set_custom_home), moving and speed control (move_to, set_velocity_profile), safety actions (stop, pause, resume), running step lists (run_sequence), polling state (get_status), and disconnecting (close).
  - Runs homing and multi-step sequences on background threads so the server stays responsive, and falls back to mock mode if a stage isn't plugged in.

- **[main.py](./main.py)**
  - Creates the FastAPI app server and declares the Pydantic data models (SequenceStep, SequencePayload, DualSequencePayload, VelocityPayload, SavedSequence) to structure incoming requests.
  - Imports and initializes one CameraController instance (camera) and two MotorController instances (motor1 and motor2 using serials 27270997 and 27271282) on startup, then calls close() on shutdown.
  - Stores the calibration_data dictionary (microns per pixel for 1x–4x zoom) and reads/writes saved routines to sequences.json.
  - Exposes all HTTP GET, POST, and DELETE routes called by the browser UI—including live MJPEG video streaming (/video_feed), image capture, automatic fiber edge-width measurement (/camera/measure_fiber), single-motor controls, and synchronized dual-motor runs (/sequence/run_both).

- **[index.html](./index.html)** – Main dashboard layout combining live video and motor controls.
- **[motors.html](./motors.html)** – Standalone page for step moves and sequence selection.
- **[camera.html](./camera.html)** – Camera settings page and live pixel-to-micron measuring tool.
- **[style.css](./style.css)** – Dark-mode styling shared across all pages.

#### How They Work Together
1. On startup, main.py creates the camera, motor1, and motor2 objects from camera_controller.py and motor_controller.py.
2. When you click a button or load the live feed in the browser (index.html, motors.html, camera.html), the page sends an HTTP request to a route in main.py.
3. main.py validates the request using its Pydantic models, then calls the matching method on camera, motor1, or motor2 (for example, camera.get_frame_jpeg() for video or motor1.run_sequence() for pulling).
4. The hardware controllers talk to the physical devices (or mock state), and main.py sends the updated status, image stream, or measurement back to the browser.

---

### Summary
- **Single Interface:** Replaced separate vendor utilities with one browser-based control hub.
- **Live Measurement:** Added calibrated on-feed pixel-to-micron measuring without exporting images.
- **Repeatable Pulls:** Synchronized opposing 1D stage motion in Python for consistent fiber tapering.

---

# Hydrogen Flame Draft Protection Enclosure

### Problem & Solution

- **Problem:** Lab air currents and HVAC drafts caused the hydrogen flame to flicker, leading to uneven fiber tapers.
- **Solution:** Built a 4040 aluminum extrusion frame with corner brackets, sliding T-slot hooks, and flame-retardant vinyl curtains to block airflow while keeping quick access to the stages.

---

### Frame Layout & Assembly

| Initial Concept Sketch | Assembled Frame (Top View) | Corner Connector Detail |
| :---: | :---: | :---: |
| ![Initial Concept Sketch](./Unrevised_Sketch_View.jpeg) | ![Frame Top View](./Frame_Top_View.jpeg) | ![Corner Joint Detail](./Frame_Corner_View.jpeg) |
| *Initial layout and dimensioning sketch* | *Top-down view of assembled frame* | *4040 corner brackets holding rails* |

#### Bill of Materials

| Item | Qty | Description | Function |
| :--- | :---: | :--- | :--- |
| **4040 Aluminum Extrusion Rails (800mm)** | 6 | Silver anodized | Vertical and upper frame rails |
| **4040 Aluminum Extrusion Rails (700mm)** | 6 | Silver anodized (27.5") | Base and cross-support rails |
| **3540 Corner Bracket Connectors** | 14 | Black anodized | $90^\circ$ rail joints |
| **Extrusion Sliding Hooks** | 12 | Black 3030/4040 T-slot hooks | Curtain hangers |
| **T-Slot Fasteners & Hex Bolts** | 1 set | M8 T-slot nuts and hex screws | Secures brackets to rail slots |
| **Draft Protection Curtains** | 4 | Flame-retardant anti-draft vinyl | Blocks ambient airflow |

---

### Summary
- **Flame Stability:** Isolated the burner zone from room drafts.
- **Repeatable Tapering:** Cut down taper variation caused by flicker or flame drift.
- **Expandable Frame:** Heavy enough to shrug off bumps and double as a mounting base for future hardware.

---

# Project Presentations & Documentation

- **[`web-GUI-presentation.pptx`](./web-GUI-presentation.pptx)** – Deck introducing the web-based control GUI to the lab group; most of the walkthrough was done live in the interface.
- **[`TOFxWGM presentation.pptx`](./TOFxWGM%20presentation.pptx)** – 5-minute introductory talk covering Tapered Optical Fiber (TOF) fabrication and Whispering Gallery Mode (WGM) resonance.
