<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="Namruth S — Embedded Systems, Robotics, Firmware" src="assets/header-dark.svg" width="100%">
  </picture>
</p>

<p align="center">
  <strong>Embedded systems, from sensor front-end to field-ready robot.</strong><br>
  I work across firmware, electronics, mechanical integration and the software people use to operate a system.<br>
  <a href="https://www.linkedin.com/in/namruth-s-80122b31a">LinkedIn</a> ·
  <a href="mailto:exotic.namruth@gmail.com">Email</a> ·
  Bengaluru, India
</p>

## Selected work

| Project | What it does | Built with |
|:--|:--|:--|
| [RÄIQKÖNEN](#r%C3%A4iqk%C3%B6nen) | 12-DOF quadruped platform for developing terrain-aware walking | ESP32 · PCA9685 · C++ |
| [FumeGuard AI](https://github.com/exotic-namruth/fumeguard-ai) | Gas detection prototype with live telemetry and dashboard | ESP32 · MQTT |
| [Quenchometer](https://github.com/exotic-namruth/quenchometer) | Cooling-curve analysis and reporting software for a thermal quenchometer | Python · desktop software |
| [DVD-R portrait etching](https://github.com/exotic-namruth/dvdr-portrait-etching) | Tools for laser etching portraits onto DVD-R media, with disc geometry calibration | Python · Linux SG_IO |
| [IDEA Lab](https://github.com/exotic-namruth/ID-LB) | Infrastructure and deployment tooling for the lab | Linux · Bash |
| [LoRa SX1278](https://github.com/exotic-namruth/LoRa-SX1278-Ra-02) | Radio experiments and circuit notes for ESP8266 and ESP32 | LoRa · Arduino |

## RÄIQKÖNEN

A four-legged robot built as a test bed for walking on terrain where wheels struggle. The current platform has calibrated joints and a gait library; the next step is closing the loop with inverse kinematics and IMU feedback.

```mermaid
flowchart LR
    CMD["Serial command"] --> GAIT["Gait phase scheduler"]
    GAIT --> TRAJ["Joint trajectory interpolation"]
    TRAJ -->|I²C| PWM["PCA9685 · 50 Hz"]
    PWM --> LEGS["4 legs · 12 joints"]
    IK["Inverse kinematics · in progress"] -.-> TRAJ
    IMU["IMU stabilisation · planned"] -.-> GAIT
```

| Working now | Next |
|:--|:--|
| Wave, ripple, crawl and phoenix gaits; posture control; per-joint calibration | Cartesian foot placement with inverse kinematics |
| 12-DOF mechanism driven by PCA9685 | IMU body levelling, then a fixed-rate STM32 control loop |

Named after Kimi Räikkönen.

## Other systems

- **Seabed deposit sensor** — two-stage sensing state machine for classifying metal-rich deposits *(SIH 2026, MoES / NCPOR)*.
- **L.O.C.U.S.T.** — surveillance rover designed to keep command, telemetry and still-image relay on 433 MHz LoRa when Wi-Fi is unavailable.
- **Sewer inspection robot** — teleoperated crawler with a drill and camera turret, using separate radios for video and control.
- **INEXIA** — six-axis arm with RoboDK-planned trajectories streamed to its controller.
- **ARGUS** — scanning radar node publishing MQTT data to a live dashboard.

## Toolkit

<p align="center">
  <img src="https://skillicons.dev/icons?i=c,cpp,py,arduino,raspberrypi,linux,git,vscode&theme=dark" alt="C, C++, Python, Arduino, Raspberry Pi, Linux, Git and VS Code" />
</p>

**Firmware** · C / C++ · FreeRTOS · ESP-IDF · I²C · SPI · UART · PWM<br>
**Hardware** · KiCad · analog front-ends · power design · bench instrumentation<br>
**Comms** · LoRa · Wi-Fi SoftAP · MQTT<br>
**Host tools** · Python · OpenCV · RoboDK API

## On the bench

- Bringing inverse kinematics to RÄIQKÖNEN, then adding IMU-based stabilisation.
- Learning STM32 HAL / LL and timer-driven control with a fixed-rate loop.
- Combining wheel odometry, IMU and ToF for rover mapping.

<p align="center"><sub>Build carefully. Test on hardware. Leave notes for the next person.</sub></p>
