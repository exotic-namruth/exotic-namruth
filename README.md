<a href="https://exotic-namruth.github.io">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img alt="Namruth S. A recorded run of a rover mapping two rooms by itself, in simulation." src="assets/header-light.svg" width="100%">
  </picture>
</a>

I build embedded systems: the firmware, the electronics around it, and the software people use to run it. Currently at the REVA AICTE IDEA Lab in Bengaluru.

**[See the work](https://exotic-namruth.github.io)**, with live models you can drive in the browser. Or reach me on [LinkedIn](https://www.linkedin.com/in/namruth-s-80122b31a) or by [email](mailto:exotic.namruth@gmail.com).

## Systems

| | What it does | Where it stands |
|:--|:--|:--|
| [**Gas pressure test rig**](https://exotic-namruth.github.io/#rig) | Holds exact chamber pressure with two on/off valves instead of a proportional regulator. ESP32-S3, FreeRTOS | Measured on the rig: 1 to 4 bar steps, within ±0.10 bar for 94 to 99% of the hold |
| [**L.O.C.U.S.T. rover**](https://exotic-namruth.github.io/#locust) | Maps rooms by itself and reports over LoRa, with no Wi-Fi. Python SLAM on a Raspberry Pi | Measured on the rover: wheels stop within 0.42 s of losing the link. The map above is a simulated run |
| [**SEOS**](https://exotic-namruth.github.io/#seos) | Shows classrooms the electricity they waste. ESP32, ESP-NOW, radar, energy metering | Deployed in two classrooms |
| [**RÄIQKÖNEN**](https://exotic-namruth.github.io/#raikkonen) | Twelve-joint quadruped with inverse kinematics and four gaits. Raspberry Pi, PCA9685 | Open loop today; motion-sensor feedback is next |
| [**MeetMark**](https://exotic-namruth.github.io/#meetmark) | Attendance backed by fingerprint and a rotating room code. ESP32, Kotlin, Node.js | Server and fingerprint pad running; full classroom trial still to do |

## Public code

- [dvdr-portrait-etching](https://github.com/exotic-namruth/dvdr-portrait-etching): draws images into the data side of a DVD-R, with drive timing measured and corrected
- [fumeguard-ai](https://github.com/exotic-namruth/fumeguard-ai): gas detector with live telemetry. First place, ProtoForge AI 2026, with team NIRVANA
- [AUTO-MATIC-BELL-SYSTEM](https://github.com/exotic-namruth/AUTO-MATIC-BELL-SYSTEM): networked bell controller

## Next

An ESP32-P4 servo controller for RÄIQKÖNEN with no SDK: my own startup code, linker script and drivers, ending in a fixed-rate control loop with its jitter measured on a scope. Planned, not started.

## Tools I work with

C, C++, Python, FreeRTOS and Kotlin. LoRa, Bluetooth LE, ESP-NOW, I²C, SPI and UART. Analog front ends, motor and servo control, signal processing, Linux and Fusion 360.
