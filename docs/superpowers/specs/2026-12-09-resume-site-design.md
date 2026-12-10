# Resume site for GitHub Pages — design

**Date:** 2026-12-09 · **Status:** awaiting approval · **Repo:** `BenW1997/BenW1997.github.io` (main, empty)

## Intent

Ben Wong's personal resume site, live at `https://benw1997.github.io`. One scannable page that works on desktop and mobile and prints like a resume. Content source: Ben's resume PDF (`Ben _Wong_Resume.pdf`) plus his LinkedIn URL.

## Goals

- Single page, semantic HTML + CSS, **no build step, no JS framework** (zero JS if possible)
- Dark forest green design approved in the visual companion (v5)
- Company logos + tech icons bundled locally in `assets/` — no hotlinking, works offline
- Print stylesheet (`@media print`) so it prints like a real resume
- Responsive: two-column desktop → stacked mobile

## Non-goals

Blog, contact form (mailto link instead), analytics, dark-mode toggle, JS interactivity, separate pages.

## Anti-goals

- **Phone number on the page** — deliberate, user's call: public sites get scraped; contact via email
- Frameworks/bundlers, hotlinked assets, animations

## Constraints

- GitHub Pages static hosting only (no server-side anything)
- Repo already cloned with `origin` set; branch `main`; empty (no commits yet)
- Windows 11 environment

## Approaches

1. **Plain HTML + CSS, no build — chosen.** Pages serves files as-is: push, live. Zero dependencies, instant load, hand-editable later.
2. React/Vue + bundler — same output, more moving parts, no user-visible benefit for one page. Rejected.
3. Jekyll/Hugo SSG — native Pages support, but a build step and toolchain for a single page. Rejected.

## Design (approved via visual companion v5)

- **Layout:** header band (name, title, contact chips: GitHub, LinkedIn, Email — no phone) → main column = experience **timeline** (logo box + role/company/dates + bullets) → **sidebar**: skills (icon chips), education (Miami logo), certifications → full-width **projects** row at the bottom.
- **Palette:** header `#1b4332`; accent/labels/dots `#2d6a4f`; timeline line `#b7e4c7`; surfaces tinted green-gray. Full-color logos (no grayscale treatment).
- **Alignment rules:** every logo inside an identical fixed box (32×26 desktop, 26×22 mobile) so text columns align; timeline dots centered in their marker column, sitting on the title line; line ends at the last dot.
- **Logos:** Fastenal, Honeywell Intelligrated, Ocado, Miami University — Wikimedia Commons, downloaded locally. ThorDrive — official GitHub org avatar (red/orange/yellow thunderbolt, pixel-verified against user's description). EHMLI / StarSource — plain text line (no public logo exists).
- **Icons:** devicon (C/C++, Python, Java, SQL via sqlite, Docker, Azure, Jenkins, MATLAB, Arduino, Raspberry Pi, Git, GitHub, LinkedIn) + simple-icons (Bluetooth). Skills without icons (Yocto, LoRA, RFID, Verilog, Quartus, FPGA, MIPS, LabVIEW) render as text chips.

## Content (from resume)

- **Header:** Ben Wong · Embedded Software Engineer · Beennn1@gmail.com · github.com/BenW1997 · linkedin.com/in/ben-wong-68b930111 · Cincinnati, OH
- **About:** 2–3 lines from the resume objective (solve embedded problems, keep acquiring skills)
- **Experience:** Fastenal — Embedded Software Engineer, Oct 2022–present (C++/bash for Fastbin line; Linux + bare-metal; BLE, LoRA, RFID, IR, Docker, Azure, Balena; Yocto images for Cortex-A7 SOM; OTA A/B partitioning; CI/CD, Jenkins). Honeywell Intelligrated — Software Engineer I, Apr–Oct 2022 (conveyor system upgrades). ThorDrive — Operational Test Engineer & Mapping Specialist, Jun 2021–Mar 2022 (Riegl lidar mapping) + Operational Test Specialist, Mar–Jun 2021 (QA/feature testing, version control). Ocado Solutions — Robotics Operator, Jun 2020–Feb 2021 (~2,000-bot grid). EHMLI Tax & Financial Planning — Accountant, 2020. StarSource — IT Desktop Support, 2019.
- **Skills, grouped (builder's call):** Languages: C/C++, Python, Java, SQL, MATLAB, Verilog, LabVIEW · Tools & platforms: Docker, Azure, Balena, Jenkins, Git, Linux, Arduino, Raspberry Pi, FPGA/Quartus, MIPS, Bluetooth, RFID, LoRA, oscilloscope/DMM
- **Projects:** Agentic AI Exploration (Summer 2026) · Car Head Unit Upgrade (Fall 2019) · Autonomous Maze Solver Robot (Spring 2017) · Bluetooth Security Lock (Spring 2017)
- **Education:** Miami University — BS Computer Engineering, minor Computer Science, Dec 2018
- **Certifications:** OSHA-10 (2021) · Scissor Lift (2023) · CPR (2022)

## Structure

```
index.html      single page, semantic sections
styles.css      layout + palette + print stylesheet
favicon.svg     builder's call: green "BW" monogram
assets/         logos (png) + icons (svg), all local
.gitignore      exists (.superpowers/)
```

## Left to the builder

- Final copy wording — condense resume bullets into tight lines (no verbatim walls)
- Fine spacing/typography within the approved palette; system font stack
- Favicon design; inline SVG envelope icon for the Email chip
- `<meta>` title/description/OG tags for link previews
- Verification in a real browser (desktop + mobile widths) and print preview