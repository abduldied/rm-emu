# RM_emu — PS3 Cloud Port on Browser

> **Status: Work in Progress (Not Done Yet)**  
> This project is actively under development. Right now, this repository serves as a **project showcase and documentation** only—backend services, streaming configs, and source files will be uploaded later once the public build is ready.

**RM_emu** is a browser-based **PS3 Cloud Port** powered by a monochrome PS3/PSP-inspired **XMB (XrossMediaBar)** interface. The goal is to let anyone play cloud-streamed PS3 titles directly in desktop and mobile browsers (including iOS Safari) over low-latency **WebRTC (WHEP)** with on-screen DualShock controls and physical PS4 DualShock 4 support—without needing a high-end PC or renting a dedicated GPU server.

## Screenshots

| PlayStation Cloud XMB | God of War III (In-Browser / Safari) |
| :---: | :---: |
| ![XMB Dashboard](screenshots/xmb.png) | ![God of War III on Safari](screenshots/gow3-safari.png) |

## How It Works

* **PS3 Cloud XMB UI:** Minimalist monochrome web dashboard with animated ribbon waves, ambient sound effects, keyboard/DS4 navigation, and a dynamic game library (`God of War III`, `Call of Duty: Black Ops II`, `Red Dead Redemption`, and more).
* **WebRTC / WHEP Streaming (`MediaMTX`):** Converts the upstream RTSP game feed into low-latency WebRTC video directly inside a native `<video>` element on desktop browsers and iPhone Safari.
* **Controller & Input Bridge (`Node.js` + `WebSockets`):** Captures virtual touch DualShock overlays and physical DS4 inputs via the Gamepad API and relays them over WebSockets to a UDP controller bridge.

## Current Progress

* **Done (Early Prototype):**
  * Monochrome PlayStation Cloud XMB interface, boot sequence, and sound effects
  * Live WebRTC/WHEP video streaming on desktop and iPhone Safari
  * Virtual DualShock overlay and physical DS4 controller detection
* **In Progress (Road to Public Release):**
  * Moving from a local test setup to a **public VPS/cloud relay** (`MediaMTX` + `server.js`) with **HTTPS/WSS** and **STUN/TURN** so anyone can connect over the internet
  * Per-user session isolation, authentication, and automated RTSP session rotation
  * Safari audio unmute reliability and input latency tuning
  * Publishing source files once the core build is complete
