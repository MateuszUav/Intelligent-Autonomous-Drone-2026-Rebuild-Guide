# Intelligent-Autonomous-Drone-2026-Rebuild-Guide

original : https://www.instructables.com/Ultimate-Intelligent-Fully-Automatic-Drone-Robot-w/

# Intelligent Autonomous Drone — 2026 Rebuild Guide

## Modernizing the "Ultimate Intelligent Fully Automatic Drone Robot (w/ RPi, Arduino)" Instructable

The original 2017 project by the Instructables author built a quadcopter around a **MultiWii flight controller** (an Arduino Pro Mini with an MPU6050 IMU), a **Raspberry Pi Zero W** running OpenCV color-blob and Haar-cascade face tracking, **HC-SR04 ultrasonic sensors** for obstacle avoidance, an analog 5.8 GHz FPV transmitter, a NEO-6M-class GPS, PWM ESCs, and a 2.4 GHz hobby RC link. The Pi talked to the MultiWii board over UART using the MultiWii Serial Protocol (MSP), injecting virtual stick commands to steer the drone toward a red ball or a face.

Almost every piece of that stack is now obsolete. MultiWii development ended years ago, Haar cascades have been replaced by neural detectors, PWM ESC signaling gave way to DShot, analog FPV gave way to digital HD, and the "Pi injects fake RC sticks" control pattern gave way to proper MAVLink GUIDED-mode control. This guide maps the original build, subsystem by subsystem, onto the 2026 industry-standard equivalent — with ArduPilot at the center, as requested.

---

## Architecture at a Glance: 2017 vs 2026

| Subsystem | Original (2017) | 2026 Standard |
|---|---|---|
| Flight controller | MultiWii (Arduino Pro Mini + MPU6050) | Pixhawk 6C/6X or Cube Orange+ (STM32H7, redundant IMUs) |
| Firmware | MultiWii 2.4 | ArduPilot Copter 4.6.x stable (4.7 in beta) |
| Companion computer | Raspberry Pi Zero W | Raspberry Pi 5 (+ AI accelerator) or Jetson Orin Nano |
| FC ↔ companion link | MSP over UART (fake RC sticks) | MAVLink 2 over UART/Ethernet, GUIDED mode |
| Companion software | Custom Python + MSP library | pymavlink / MAVSDK-Python, ROS 2 optional |
| Vision | OpenCV HSV color blob + Haar cascade face | YOLO-class NN detection on NPU/GPU, ArUco/AprilTag precision landing |
| Obstacle avoidance | HC-SR04 ultrasonic | TFmini/TF-Luna lidar or 360° lidar / depth camera into ArduPilot's proximity + BendyRuler |
| ESCs | PWM (SimonK/BLHeli) | 4-in-1 32-bit ESC, AM32 firmware, bidirectional DShot |
| RC link | 2.4 GHz FlySky/Turnigy PPM | ExpressLRS (CRSF), EdgeTX radio |
| FPV video | Analog 5.8 GHz + CMOS cam | DJI O4 Air Unit (or OpenIPC/Walksnail), 1080p+ digital |
| GPS | u-blox NEO-6M | u-blox M10 (or F9P RTK for cm-level) |
| Telemetry | 433 MHz SiK radio (optional) | SiK still fine; better: Wi-Fi/4G MAVLink via companion, or ELRS MAVLink telemetry |
| Battery | 3S LiPo, XT60 | 4S–6S LiPo or Li-ion pack, smart power module with current sensing |
| Simulation | none | ArduPilot SITL + Gazebo before every real flight |

---

## Part 1 — Frame and Propulsion (original steps: frame build, motors, ESCs, props)

### Frame
The original used a hobby-grade X-frame. Today, for a camera + companion-computer quad, the sweet spot is a **5"–7" carbon FPV freestyle/long-range frame** (e.g., iFlight Chimera 7, GEPRC Crocodile) if you want compactness, or a **450-mm class kit** (Holybro X500 V2, S500) if you want easy mounting space for a Pixhawk, GPS mast, and companion computer. The X500 V2 is the de-facto "ArduPilot dev platform" and is what most university labs fly.

### Motors and props
Brushless motors haven't changed conceptually, but sizing has standardized: **2216 ~900 KV with 10" props on 4S** for a 450 frame, or **2806.5 ~1300 KV on 6S** for a 7" build. Buy from T-Motor, iFlight, or Brotherhobby rather than no-name clones — magnet and bearing quality is the difference between a smooth ArduPilot tune and endless vibration chasing.

### ESCs — the biggest change
The original used individual PWM ESCs. In 2026:

- Use a **4-in-1 ESC** (45–60 A, 32-bit) — one board, four outputs, built-in current sensor.
- <cite index="26-1">BLHeli_32, the longtime gold standard, was discontinued by its developer in 2024</cite>, and <cite index="23-1">its licensing servers have been shut down</cite>. <cite index="24-1">AM32 is the open-source replacement with the same feature set BLHeli_32 had before it became unavailable</cite>, and new ESCs increasingly ship with AM32 preinstalled. **Buy an AM32 ESC for a new build.**
- Run **bidirectional DShot** (DShot600). This gives the flight controller per-motor RPM telemetry, which ArduPilot uses for its **harmonic notch filter** — dramatically cleaner gyro data and a better tune than anything possible in the MultiWii era.
- <cite index="24-1">ArduPilot supports pass-through configuration of AM32 ESCs via the AM32 Configurator while the ESCs stay connected to the autopilot</cite> — no signal-wire rewiring needed to change motor direction or timing.

---

## Part 2 — Flight Controller and Firmware (original steps: MultiWii setup, sensor calibration, PID tuning)

### Hardware
Replace the MultiWii board with a modern STM32H7 autopilot:

- **Budget / compact:** Holybro Pixhawk 6C Mini, or an FPV-style H743 board (Kakute H7, SpeedyBee F405 V4 at the very low end).
- **Recommended:** <cite index="17-1">Holybro Pixhawk 6X — STM32H7 CPU, vibration-isolated redundant IMUs, double-redundant barometers, IMU heating, and integrated Ethernet for high-speed connection to a companion computer</cite>.
- **Industrial alternative:** Cube Orange+. <cite index="21-1">The Pixhawk 6X is roughly half the price of the Cube Orange+ with H7 processing and triple-redundant IMUs, while the Cube has a more modular ecosystem preferred for high-reliability applications</cite> — a "Honda vs Toyota" choice.

### Firmware
Flash **ArduPilot Copter** via Mission Planner or QGroundControl. <cite index="8-1">Copter 4.6.3 is the current stable release (November 2025)</cite>, with <cite index="13-1">4.7.0 in beta as of mid-2026</cite>. Everything the original project hand-rolled — GPS waypoints, altitude hold, position hold, return-to-home — is built in, plus modes that didn't exist in MultiWii: Loiter, Auto missions, Guided (companion control), Smart RTL, precision landing, terrain following, and object avoidance.

Setup flow (replaces the original's MultiWiiConf steps):
1. Install Mission Planner, flash Copter stable, select **X-frame quad**.
2. Mandatory calibration: accelerometer, compass ("compass dance"), radio, ESC (DShot needs no throttle calibration), motor order/direction test via Mission Planner's motor test tab.
3. Set `MOT_PWM_TYPE = DShot600`, enable the RPM-based harmonic notch (`INS_HNTCH_ENABLE = 1`, `INS_HNTCH_MODE = 3`).
4. Configure battery monitor from the 4-in-1 ESC's current sensor or the power module.
5. First flights in Stabilize → AltHold → Loiter, then run **AutoTune** — the modern replacement for the original's manual PID tuning steps.

---

## Part 3 — Radio Control (original steps: Turnigy/FlySky TX binding, PPM setup)

Replace the 2.4 GHz hobby link with **ExpressLRS (ELRS)**:

- <cite index="44-1">ExpressLRS is an open-source LoRa-based control link with 2–4 ms latency and 10 km+ range, running on 2.4 GHz or 868/915 MHz, with receivers under ~£15</cite>. It has become the standard link for self-built drones.
- <cite index="44-1">ELRS 4.0 (February 2026) added smarter dynamic power, automatic antenna diversity modes, doubled telemetry bandwidth in Gemini mode, and a customizable arming switch — but it is not backward compatible with 3.x, so update TX and RX together, and it requires EdgeTX 2.11+</cite>.
- Radio: **RadioMaster Boxer or TX15** (built-in ELRS, EdgeTX OS).
- Receiver wiring: full UART on the FC (not the legacy RCIN pin — <cite index="17-1">CRSF/ELRS requires a true UART connection</cite>), `SERIALx_PROTOCOL = 23` (RCIN), protocol CRSF. You get RC + telemetry (link stats, GPS, battery) on one wire pair, and ELRS can even carry MAVLink telemetry to your radio.

---

## Part 4 — FPV Video (original steps: analog 5.8 GHz TX, CMOS camera, monitor)

Analog FPV is legacy. The 2026 mainstream is **digital HD**:

- **DJI O4 Air Unit** — <cite index="43-1">8.2 g, 1/2-inch sensor, records 4K/60fps onboard</cite>, with <cite index="41-1">lower latency and better light handling than the O3</cite>. Pair with DJI Goggles 3/N3. Wire its UART to the flight controller and enable **MSP DisplayPort** so the ArduPilot OSD (mode, battery, GPS, home arrow) renders in the goggles.
- Keep ELRS for control even with DJI video — <cite index="46-1">DJI's own RC link fails together with the video link, whereas a separate ELRS link typically outlasts the video signal significantly</cite>.
- Open-source alternatives if you want hackability: **Walksnail Avatar** or **OpenIPC** (Wi-Fi broadcast video on generic hardware).
- Second video path: since a companion computer is onboard anyway, stream the AI camera's feed as **H.265 RTSP/WebRTC over Wi-Fi or 4G/LTE** to QGroundControl — this is how commercial platforms do beyond-visual-range video, and it lets you watch exactly what the vision pipeline sees. Check your local rules (in the EU, 5.8 GHz video power is limited to 25 mW EIRP; a HAM license is required for higher power in many jurisdictions).

---

## Part 5 — GPS and Precision Navigation (original steps: NEO-6M GPS, GPS hold)

- Baseline: **u-blox M10 module with integrated compass** (Holybro M10, Matek M10Q). <cite index="59-1">M10 receives all four GNSS constellations concurrently (GPS, Galileo, GLONASS, BeiDou) with update rates up to 10 Hz on four concurrent constellations</cite> — versus the original NEO-6M's single-constellation ~1.5–2.5 m wander. Mount it on a mast, away from ESC current paths.
- Precision option: <cite index="56-1">a u-blox F9P-based RTK module (Holybro H-RTK F9P) delivers centimetre-level positioning, but requires a base station or an NTRIP correction service; without corrections it falls back to roughly 1.5–2.5 m</cite>. ArduPilot + Mission Planner handle RTK injection natively. For a follow-me/tracking drone, M10 is enough; for repeatable precision landing or mapping, go F9P.
- Add a **downward rangefinder** (TF-Luna or TFmini-S I2C lidar, or the optical-flow + lidar combos like Matek 3901-L0X) for accurate low-altitude hold, terrain-following, and smooth landings — a huge upgrade over barometer-only altitude near the ground.

---

## Part 6 — Obstacle Avoidance (original steps: HC-SR04 ultrasonic sensors)

The original strapped ultrasonic sensors to each arm and had the Pi veto flight commands. ArduPilot now does this natively and far better:

- **Sensors:** forward/lateral **TFmini-S / TF-Luna lidars** (12 m range, sunlight-tolerant, I2C/UART — everything HC-SR04 wasn't), or a single **360° 2D lidar** (RPLidar C1) feeding ArduPilot's proximity library, or a **depth camera** (Intel RealSense D435i via companion computer, or a Luxonis OAK-D which runs the neural network on-camera).
- **Firmware side:** configure `PRX1_TYPE` for the sensor, then enable **BendyRuler path planning** (`OA_TYPE = 1`) — the drone autonomously steers around obstacles in Loiter/Auto/Guided/RTL instead of just stopping. "Simple avoidance" (`AVOID_ENABLE`) provides the stop/slide behavior in pilot-controlled modes.
- The Copter 4.x proximity stack supports up to 3 simultaneous proximity sensors plus rangefinders in every orientation, all fused — no custom Arduino code required.

---

## Part 7 — The "Intelligence": Companion Computer and Vision (original steps: RPi Zero W, PiCamera, OpenCV red-ball/face tracking, MSP control)

This is the heart of the original project, and it's where 2026 changes the most.

### Hardware
- **Raspberry Pi 5 (8 GB)** + **Camera Module 3** (or Global Shutter camera for fast motion) + **Raspberry Pi AI HAT+ (Hailo-8/8L NPU, 13–26 TOPS)**. The Hailo runs YOLOv8-class detectors at 30+ FPS — the Pi Zero W managed a Haar cascade at ~2 FPS.
- **Alternative:** <cite index="31-1">NVIDIA Jetson Orin Nano — up to 40 TOPS in the smallest Jetson form factor, with 1024 CUDA cores and 32 Tensor cores</cite> — if you want CUDA/TensorRT and ROS 2 GPU acceleration. Heavier and hungrier than a Pi 5; choose it if you're going full autonomy research.
- Power the companion from a regulated 5 V/5 A BEC off the main pack, never from the FC's rail.

### Connection to ArduPilot
- Wire a FC TELEM UART to the Pi's UART (or use Ethernet on a Pixhawk 6X). <cite index="34-1">Set the port to MAVLink2 (`SERIALx_PROTOCOL = 2`) at 921600 baud, which comfortably carries high-rate telemetry streams</cite>.
- Run **mavlink-router** or MAVProxy on the Pi to fan the stream out to your vision app, a logging service, and the ground station simultaneously.

### Software — replacing MSP stick-injection
The original faked RC inputs over MSP. The modern pattern: put the copter in **GUIDED mode** and send position/velocity targets. <cite index="34-1">The flight controller keeps handling stabilization while the companion sends high-level navigation commands, and the pilot can always reclaim control by flipping the mode switch</cite> — a clean, safe separation of concerns.

Library choice in 2026:
- **pymavlink** — the low-level standard; <cite index="61-1">it underpins MAVProxy, DroneKit, and countless companion applications, supports Python 3.5+, and handles MAVLink 1 and 2</cite>. Most ArduPilot-specific work is done directly in pymavlink today.
- **MAVSDK-Python** — <cite index="65-1">the modern high-level replacement for DroneKit</cite>, async-first; historically PX4-centric but with growing ArduPilot support.
- **DroneKit** — the library every old tutorial (including the original project era) points to — is effectively unmaintained; <cite index="60-1">the project itself is openly looking for maintainers to keep it alive</cite>. Don't start new code on it.
- **ROS 2 (Jazzy) + ArduPilot's native DDS/micro-ROS interface or MAVROS** — the industry-grade path if you want SLAM, Nav2, or multi-sensor fusion. Overkill for ball-following; standard for research.

### Vision pipeline — replacing the red ball and Haar cascades
- **Detection:** YOLOv8/YOLO11-n running on the Hailo NPU (or TensorRT on Jetson). Detects people, or any custom-trained target, robustly in varied lighting — no more HSV threshold tuning for a specific red ball.
- **Tracking:** pair the detector with a lightweight tracker (ByteTrack) so the target keeps its ID between frames.
- **Control loop:** target pixel offset → PID → `SET_POSITION_TARGET_LOCAL_NED` velocity commands in GUIDED mode at 10–20 Hz. This is the direct descendant of the original's "steer toward the blob" loop, but the FC's EKF does the hard stabilization work.
- **Precision landing:** replace "land roughly on GPS" with an **ArUco/AprilTag pad**: the companion detects the tag and sends `LANDING_TARGET` MAVLink messages; ArduPilot's PLND precision-landing controller centers the drone during descent. (An IR-LOCK beacon is the plug-and-play commercial version.)

---

## Part 8 — Telemetry and Ground Station (original steps: laptop + MultiWiiConf/serial monitor)

- **Mission Planner** (Windows) or **QGroundControl** (cross-platform) — plan waypoint missions, geofences, rally points; live-tune parameters; analyze DataFlash logs.
- Links, pick any/all: classic **SiK 915/433 MHz radio** for a dedicated long-range telemetry pipe; **ELRS MAVLink telemetry** to your radio; or **Wi-Fi/LTE MAVLink via the companion** (mavlink-router → UDP), which also carries video.
- Enable full DataFlash logging and learn the log analyzer — post-flight vibration/EKF review is how modern tuning is actually done.

---

## Part 9 — Power (original steps: 3S LiPo, power distribution board)

- **4S–6S LiPo** (higher voltage = lower current = cooler wiring) through a **smart power module** (Holybro PM02D/PM06, or the I2C digital modules on the 6X) so ArduPilot gets calibrated voltage *and* current for failsafes and mAh accounting.
- For maximum endurance on a slow camera drone, **Li-ion packs** (21700 cells, e.g., 6S2P) roughly double flight time at the cost of peak current.
- Configure battery failsafes properly: low-battery → RTL, critical → Land. The original had none; this is non-negotiable now.

---

## Part 10 — New Steps That Didn't Exist in 2017

1. **Simulate first.** ArduPilot **SITL** (+ Gazebo) lets you run your exact companion-computer code against a simulated copter — same MAVLink port, same GUIDED commands. Test the whole follow-me pipeline on your desk. <cite index="37-1">SITL mirrors real-world communication dynamics, so companion scripts can be validated in simulation before deploying on physical UAVs</cite>.
2. **Regulatory compliance.** In 2026 this build legally requires attention: **Remote ID broadcast** in the US (FAA) and EU (Direct Remote ID under EASA class rules) — add an ArduPilot-compatible RID beacon module (e.g., Holybro RemoteID, using ArduPilot's OpenDroneID support) — plus operator registration, and in the EU an A1/A3 certificate. Autonomous "follow a face" flight over people is restricted almost everywhere; test in open areas within visual line of sight.
3. **Failsafe matrix.** Configure RC-loss, GCS-loss, battery, EKF, and geofence failsafes in ArduPilot and *test each one deliberately*.
4. **Vibration & tune verification.** Check `VIBE` levels and FFT in logs before trusting autonomous modes; run AutoTune once vibrations are clean.

---

## Suggested 2026 Bill of Materials (mid-range build)

| Item | Example part | ~Price (USD) |
|---|---|---|
| Frame | Holybro X500 V2 kit (frame+motors+ESC+props) | $180 |
| Flight controller | Holybro Pixhawk 6C | $200 |
| GPS/compass | Holybro M10 | $40 |
| RC system | RadioMaster Boxer ELRS + RP1 receiver | $170 |
| FPV | DJI O4 Air Unit + Goggles N3 | $330 |
| Companion | Raspberry Pi 5 8GB + AI HAT+ (26 TOPS) + Camera Module 3 | $220 |
| Lidar (down + forward) | 2× TFmini-S / TF-Luna | $60 |
| Battery + charger | 4S 5000 mAh LiPo + ISDT charger | $120 |
| Power module, BEC, wiring | PM02 + 5V/5A BEC | $40 |
| Remote ID module | Holybro RemoteID | $40 |
| **Total** | | **~$1,400** |

(Budget path: SpeedyBee F405 V4 stack + M10Q + used analog FPV + Pi 5 without HAT ≈ $600, at the cost of redundancy and detection FPS.)

---

## Migration Map: Original 31 Steps → 2026 Equivalent

| Original step group | What replaces it |
|---|---|
| Background, theory of multirotors | Unchanged — still worth reading; add ArduPilot docs "First Time Setup" |
| Frame assembly, soldering PDB | Same skills; 4-in-1 ESC removes most PDB soldering |
| MultiWii board setup, MultiWiiConf | Mission Planner + Copter 4.6 firmware flash and mandatory calibrations |
| Manual PID tuning | AutoTune + harmonic notch from bidirectional DShot RPM |
| FlySky TX bind, PPM | ELRS bind phrase, CRSF on a UART, EdgeTX radio |
| NEO-6M GPS + MultiWii GPS-hold | u-blox M10 (or F9P RTK), Loiter/Auto/RTL native in ArduPilot |
| HC-SR04 obstacle sensors + Pi veto code | TFmini/RPLidar → ArduPilot proximity + BendyRuler avoidance |
| RPi Zero W + PiCamera install | RPi 5 + AI HAT+ + Camera Module 3 (or Jetson Orin Nano) |
| MSP serial protocol code | MAVLink 2 via pymavlink/MAVSDK, GUIDED-mode velocity targets |
| OpenCV red-ball HSV tracking | YOLO on NPU + ByteTrack + PID → velocity commands |
| Haar-cascade face following | Same YOLO pipeline with a person/face model |
| Analog FPV TX + camera | DJI O4 Air Unit with MSP DisplayPort OSD |
| "Fly it!" | SITL/Gazebo validation → failsafe tests → supervised outdoor flights, Remote ID active |

---

### Key sources
- ArduPilot documentation: ardupilot.org (Copter setup, BLHeli/AM32 passthrough, companion computers, precision landing, object avoidance)
- ArduPilot release notes: github.com/ArduPilot/ardupilot
- Oscar Liang FPV guides (ELRS, AM32, O4 build): oscarliang.com
- Holybro product docs: docs.holybro.com
- MAVLink/pymavlink/MAVSDK docs: mavlink.io, mavsdk.mavlink.io
