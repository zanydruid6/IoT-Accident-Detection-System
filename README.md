![IoT Accident Detection System cover](cover.png)

<div align="center">

# IoT Accident Detection System

**Crash detection with GSM location alerts**

![IoT sensors](https://img.shields.io/badge/IoT_sensors-informational?style=for-the-badge) ![GSM](https://img.shields.io/badge/GSM-informational?style=for-the-badge) ![Proteus](https://img.shields.io/badge/Proteus-informational?style=for-the-badge)

![Status](https://img.shields.io/badge/Status-Portfolio_Project-blue?style=for-the-badge)

</div>

---

## Overview

A vehicle system that detects a crash and immediately sends an alert with the accident location via a GSM module, simulated in Proteus before building the prototype.

## Highlights

- Real-time crash detection with IoT sensors
- GSM alerts with accident location
- On-board LCD readout
- Optimised power use for continuous monitoring

## Tools and methods

| Area | Detail |
|---|---|
| Category | Electrical and Robotics |
| Tools | IoT sensors, GSM, Proteus |

## Repository contents

- `cover.png`: project cover (1280 x 640), also the social preview image
- `README.md`: this file
- `meta.txt`: repository description and topics for setup

Source material is drawn from Hafizur Rahman Chowdhury's portfolio. Project images are shown whole and uncropped in the cover.

## Author

**Hafizur Rahman Chowdhury**, Medical Physics and Biomedical Instrumentation Graduate, Tampere University.

- GitHub: https://github.com/zanydruid6
- LinkedIn: https://www.linkedin.com/in/hafizur-rahman-chowdhury-96387b192/
- ORCID: https://orcid.org/0009-0004-8128-5737

Educational and portfolio project. Not a medical device and not for clinical use.

## Block diagram

```mermaid
flowchart LR
 Crash[Crash sensors] --> MCU[Controller]
 MCU --> GSM[GSM module]
 GSM --> Alert[Alert with location]
 MCU --> LCD[LCD readout]
```

Diagram drawn from the components documented above. It is a system block diagram, not a wiring schematic.

## Arduino code

- `arduino/accident_detection_example.ino`: example reconstruction sketch showing the documented flow. It is not the original project code, and pin numbers are examples.

## Hardware and circuit images

The project image is in `cover.png` at the top of this README, shown whole. Local source note: no separate hardware photo found locally, cover.png only. Separate binary photo files cannot be pushed through the current GitHub connector text route, so no photo is fabricated here.
