# Abdelrahman Hamada — Engineering Portfolio

A responsive, static portfolio website for my engineering work, with downloadable role-specific CVs.

**Portfolio website:** [Open the live site](https://AbdelrahmanHamada05.github.io/Abdelrahman-Hamada-Portfolio/)

> Enable GitHub Pages in **Settings → Pages** (branch `main`, folder `/(root)`) to publish the site at this address.


**Primary focus:** Embedded Firmware & Real-Time Systems  
**Second track:** Digital Design, RTL Verification & FPGA/ASIC Flows

## Visit the portfolio

The site is built with plain HTML, CSS, and JavaScript so it can be hosted as a static GitHub Pages site without a build pipeline.

## What's inside

- Overview and engineering focus
- Filterable projects across embedded, digital design, and software
- Experience, education, and achievements
- Three downloadable CVs: General, Digital IC, and Software Engineering
- Responsive navigation, scroll reveals, and reduced-motion support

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
