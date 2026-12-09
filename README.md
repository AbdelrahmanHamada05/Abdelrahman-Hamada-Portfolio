# Abdelrahman Hamada — Engineering Portfolio

A responsive, static portfolio website for my engineering work, with downloadable role-specific CVs.

**Portfolio website:** [Open the live site](https://AbdelrahmanHamada05.github.io/Abdelrahman-Hamada-Portfolio/)

**Quick CV links:** [View General CV](assets/cv/Abdelrahman_Hamada_Abdelsamad_CV_Full.pdf) · [View Embedded CV](assets/cv/Abdelrahman_Hamada_Abdelsamad_CV_Embedded_SW.pdf)

> Enable GitHub Pages in **Settings → Pages** (branch `main`, folder `/(root)`) to publish the site at this address.


**Primary focus:** Embedded Firmware & Software Development (including real-time systems)  
**Second track:** Digital Design, RTL Verification & FPGA/ASIC Flows

## Visit the portfolio

The site is built with plain HTML, CSS, and JavaScript so it can be hosted as a static GitHub Pages site without a build pipeline.

## What's inside

- Overview and engineering focus across embedded firmware and software development
- Filterable projects across embedded, digital design, and software
- Experience, education, and achievements
- Three downloadable CVs: General, Embedded & Software, and Digital IC
- Responsive navigation, scroll reveals, and reduced-motion support


## Experience and technical instruction

- **IEEE CUSB RAS Branch — Embedded Systems Member & Instructor (Nov 2026–Present):** helping students preparing to apply develop their embedded-systems skills through technical sessions and projects.
- **Cairo University Eco-Racing Team (CUERT) — Firmware Developer (Aug 2026–Present):** contributing to embedded sensing and actuating systems across the team's STM32G4 and ESP32 firmware platforms.

## CUERT team firmware work

I contribute to firmware development with the [Cairo University Eco-Racing Team (CUERT)](https://github.com/CUERT-dev). The public CUERT organization includes two related but separate sensing-node firmware targets:

- **[STM32G431 Embedded Sensing Node](https://github.com/CUERT-dev/EmbeddedSensingNode)** — targets the NUCLEO-G431RB and documents the sensing-node architecture intended for sensor acquisition and CAN telemetry. Its public README currently describes an on-board LED bring-up baseline.
- **[ESP32 Sensing Node](https://github.com/CUERT-dev/ESP32-Sensing-Node)** — a separate ESP32-S / ESP-IDF firmware baseline. Its public README currently describes a periodic startup heartbeat; sensor pins are not configured in that starter state.

These are distinct MCU firmware repositories within the team's broader embedded work, not a claim that the two boards already operate as one completed integrated system.

## STM32G4 Nucleo pin-configuration planning

I prepared a provisional pin and peripheral-allocation plan for the CUERT vehicle architecture, assuming **NUCLEO-G431RB / STM32G431RBT6 on MB1367**. The planning work organizes SPI, I²C, USART, FDCAN, timer, ADC, GPIO, and EXTI resources across the sensing and actuating nodes, with supporting interface summaries, module connector references, and open verification items.

The proposed assignments are candidates, not released wiring. The plan records checks for board/package identity, alternate-function and timer conflicts, connector/jumper routing, sensor electrical levels, and external interface requirements.

[Read the STM32G4 Nucleo pin-planning summary](docs/STM32G4-Nucleo-Pin-Configuration-Plan.md).
**Full pin-planning workbook:** [Open the Google Sheets document](https://docs.google.com/spreadsheets/d/1Q8lrIdIIrETI6ns2jyzbYoYIYlYsi3h1KrwL7fBuNZo/edit?usp=sharing)


## Run locally

Open `index.html` in a browser, or serve the directory with any static file server.

## Deploy with GitHub Pages

1. Open this repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. GitHub Pages will publish the static site at the repository's Pages URL once deployment completes.

No build step or workflow file is required.

## Main files

- `index.html` — site structure and content
- `styles.css` — responsive visual system
- `script.js` — navigation, project filters, reveal effects, and scroll progress
- `assets/cv/` — downloadable CV PDFs

## Notes

Project descriptions are intentionally scoped to the work documented in the linked repositories and CVs. The RTOS bridge currently demonstrates PWM outputs with LEDs; it is not presented as a production vehicle controller. SPI and UART RTL repositories are marked as awaiting simulator verification.
