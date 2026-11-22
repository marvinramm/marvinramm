<h1 align="center">Hi, I'm Marvin 👋</h1>

<p align="center">
  <b>Hardware & embedded engineer from Berlin</b><br>
  I design PCBs, simulate systems and write the firmware that brings them to life.
</p>

<p align="center">
  <a href="https://ramm-eng.de"><img src="https://img.shields.io/badge/Website-ramm--eng.de-0e0e10?style=flat-square" alt="Website"></a>
  <a href="https://www.linkedin.com/in/marvinramm"><img src="https://img.shields.io/badge/LinkedIn-marvinramm-0a66c2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:marvin@ramm-eng.de"><img src="https://img.shields.io/badge/Mail-marvin%40ramm--eng.de-555?style=flat-square&logo=maildotru&logoColor=white" alt="E-Mail"></a>
</p>

---

### About me

- 🎓 **B.Eng. Microsystems Engineering**, HTW Berlin. Next up: **M.Sc. Computer Engineering** (2027).
- 🔬 Bachelor's thesis: zero-crossing switching makes mechanical relays last **at least 32× longer**. I built the automated test bench for it from scratch.
- 🛠️ Work: hardware development, test benches and automation with robot arms.
- 🏠 Off the clock: self-hosting (Proxmox, Unraid, Home Assistant) and wrenching on motorcycles.

### Featured projects

<table>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/codemarv42/RLG-Relay-Lasting-Guard"><img src="assets/rlg.jpg" alt="RLG test bench"></a>
      <h4><a href="https://github.com/codemarv42/RLG-Relay-Lasting-Guard">RLG – Relay Lasting Guard</a></h4>
      Automated relay lifetime test bench (Bachelor's thesis). Two boards, galvanically isolated via TOSLINK, ESP32 firmware with µs-accurate zero-crossing switching. Result: <b>≥ 32× (resistive) / ≥ 118× (capacitive)</b> longer relay life.<br>
      <sub><code>ESP32</code> <code>FreeRTOS</code> <code>230 V design</code> <code>Fusion Electronics</code> <code>Data analysis</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/codemarv42/RoboCore"><img src="assets/robocore.jpg" alt="RoboCore robot"></a>
      <h4><a href="https://github.com/codemarv42/RoboCore">RoboCore</a></h4>
      Control electronics of a RoboCup Rescue Line robot (team project). Raspberry Pi HAT with ESP32-S3, dual motor driver and power management, plus a custom light sensor bar.<br>
      <sub><code>ESP32-S3</code> <code>4-layer PCB</code> <code>Raspberry Pi</code> <code>Robotics</code></sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <a href="https://github.com/codemarv42/GMZ-Geiger-Counter"><img src="assets/geigeros.jpg" alt="Geiger counter"></a>
      <h4><a href="https://github.com/codemarv42/GMZ-Geiger-Counter">GMZ Geiger Counter</a></h4>
      Handheld Geiger counter in three hardware generations, with its own firmware GeigerOS. Jugend forscht regional winner 2021, several devices sold to a laboratory. Two counter tubes, touch display, SD logging, BLE app.<br>
      <sub><code>ESP32</code> <code>High voltage</code> <code>Embedded UI</code> <code>Jugend forscht</code></sub>
    </td>
    <td width="50%" valign="top">
      <a href="https://github.com/marvinramm/NanoBot"><img src="assets/nanobot.jpg" alt="NanoBot robot"></a>
      <h4><a href="https://github.com/marvinramm/NanoBot">NanoBot</a></h4>
      Autonomous robot for RoboCup Junior Rescue Line. I designed the electronics, the 3D-printed mechanics and the firmware myself, over two revisions. The <b>PCB is the chassis</b> and carries an ESP32, 8 light sensors, colour and ToF sensors, a gyro and a servo gripper. The firmware, NanoOS, handles gaps, green markers, ramps and obstacles.<br>
      <sub><code>ESP32</code> <code>2-layer PCB</code> <code>Robotics</code> <code>3D printing</code></sub>
    </td>
  </tr>
</table>

### Toolbox

| | |
|---|---|
| **Hardware** | Schematic & PCB design (2/4-layer), Fusion Electronics, mains-voltage design (IPC-2221), SMD assembly & rework |
| **Firmware** | C / C++, ESP32 (Arduino, FreeRTOS), AVR, Python |
| **Simulation & CAD** | Ansys (structural, thermal, FEM/CFD), Fusion 360, tolerance analysis |
| **Lab** | Test benches, oscilloscope, profilometer & microscopy, measurement automation |
| **Infrastructure** | Proxmox, Unraid, Docker, OPNsense, Home Assistant |

<p align="center"><sub>More about me and my projects at <a href="https://ramm-eng.de">ramm-eng.de</a></sub></p>
