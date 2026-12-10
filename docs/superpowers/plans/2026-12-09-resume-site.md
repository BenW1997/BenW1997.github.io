# Resume Site Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build and ship Ben Wong's single-page resume site (timeline + sidebar, dark forest green) to `https://benw1997.github.io` as plain HTML/CSS on GitHub Pages.

**Architecture:** One `index.html` + one `styles.css`, zero JS, zero build step, all assets local under `assets/`. Sections: header band → two-column body (experience timeline main / skills-education-certifications sidebar) → full-width projects row → print stylesheet.

**Tech Stack:** HTML5, CSS3 (custom properties, flex/grid, `@media` queries). No frameworks, no bundler.

**Spec:** `docs/superpowers/specs/2026-12-09-resume-site-design.md`

## Global Constraints

- **No phone number anywhere on the page** (user's explicit decision). Contact = email `Beennn1@gmail.com`, GitHub `https://github.com/BenW1997`, LinkedIn `https://www.linkedin.com/in/ben-wong-68b930111`.
- Plain HTML + CSS only: **no JavaScript, no build step, no external requests** — every `src`/`href` asset is local (`assets/…` or inline SVG).
- Palette (exact): header band `#1b4332`; accent/labels/dots `#2d6a4f`; timeline line `#b7e4c7`; header chips bg `#2d6a4f` text `#d8f3dc`; header subtitle `#a3d9b1`; project card bg `#f2f8f4` border `#d4e6da`; sidebar bg `#f4f8f5` border `#e3e9e5`; skill chip border `#dde7e0`; hollow dot border `#74c69d`. Full-color logos (no grayscale).
- Logo boxes: **32×26px desktop, 26×22px mobile**, `object-fit:contain`, centered — text column must start at the same x for every entry.
- Timeline dots: centered in a 10px marker column (8px mobile), sitting on the title line; connecting line ends cleanly at the last dot.
- System font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif`). Desktop breakpoint: two columns ≥800px, stacked below.
- Content strings come from the spec's **Content** section verbatim (names, dates, emails, URLs).
- Repo `BenW1997/BenW1997.github.io`, branch `main`, currently zero commits. Commit via the eval `commit` namespace (`commit.draft()` → `d.commit(subject, body)`), never raw `git add`/`git commit`. Push with `git push -u origin main` at the end.

## Review Focus

1. **Narrow mobile (≤360px):** long title "Operational Test Engineer & Mapping Specialist" must wrap inside its column, never overflow the viewport. → Task 3 geometry check at 360px width.
2. **Wordmark logos in fixed boxes:** Honeywell Intelligrated and Ocado logos are wide; inside the 32×26 box they must scale down fully (`object-fit:contain`), never crop. → Task 3: assert every logo `img` has `naturalWidth/boxWidth` consistent + `object-fit:contain` computed; user eyeballs legibility.
3. **Print:** browsers strip background colors; the print version must stay readable using borders/text, not fills. → Task 6: print CSS review + headless PDF generation.
4. **Broken asset paths:** a typo'd filename shows a broken-image icon. → Task 1 verifies every copied file exists and is non-empty; Task 7 asserts every `src` in `index.html` resolves to an existing file.
5. **Contact link typos:** a wrong `mailto:`/GitHub/LinkedIn href is a silent dead end. → Task 7 asserts the three hrefs match the spec strings exactly.

---

### Task 1: Assets & favicon

**Files:**
- Create: `assets/` (19 files copied), `favicon.svg`

**Interfaces:**
- Produces: `assets/fastenal.png`, `assets/honeywell-intelligrated.png`, `assets/ocado.png`, `assets/miamioh.png`, `assets/thordrive.png`; `assets/icon-{cpp,python,java,sqlite,docker,azure,jenkins,matlab,arduino,raspberrypi,bluetooth,git,github,linkedin}.svg`; `favicon.svg`. Later tasks reference these exact paths.

- [ ] **Step 1: Copy assets from the brainstorm content dir**

Source dir: `.superpowers/brainstorm/1073741825-1796861013/content/`. Copy the 5 logo PNGs and 14 icon SVGs listed under Interfaces into `assets/`.

- [ ] **Step 2: Verify every asset exists and is non-empty**

Run (repo root): `ls -l assets/ | wc -l` → 20 lines (19 files + total line); each file >0 bytes (`find assets -size 0` → empty).

- [ ] **Step 3: Create `favicon.svg`**

Simple SVG: rounded square `#1b4332`, white bold letters "BW" centered (viewBox `0 0 64 64`, font-size ~28, `font-family` sans-serif stack, `text-anchor="middle"`).

- [ ] **Step 4: Commit**

Include `assets/`, `favicon.svg`, `docs/` (design doc + this plan) in the first commit: subject `feat: resume site assets and design docs`.

---

### Task 2: Page shell, header band, about

**Files:**
- Create: `index.html`, `styles.css`

**Interfaces:**
- Consumes: `favicon.svg`, `assets/icon-github.svg`, `assets/icon-linkedin.svg` (Task 1)
- Produces: HTML skeleton with `<head>` (title `Ben Wong — Embedded Software Engineer`, meta description, OG tags, `<link rel="icon" href="favicon.svg">`, `<link rel="stylesheet" href="styles.css">`), `<header class="site-header">`, `<section id="about">`, `<main class="layout">` (empty columns for Tasks 3–4), `<section id="projects">` (empty for Task 5). CSS custom properties on `:root`: `--green-900:#1b4332; --green-700:#2d6a4f; --green-200:#b7e4c7; --card-bg:#f2f8f4; --card-border:#d4e6da; --sidebar-bg:#f4f8f5; --sidebar-border:#e3e9e5; --chip-border:#dde7e0; --dot-border:#74c69d;` plus reset (`*{box-sizing:border-box}`), body font stack, `.container` max-width 960px centered.

- [ ] **Step 1: Write `index.html` header + about**

Header content (exact strings): name `Ben Wong`; subtitle `Embedded Software Engineer`; location `Cincinnati, OH`; three contact chips linking `mailto:Beennn1@gmail.com` (inline SVG envelope icon + `Beennn1@gmail.com`), `https://github.com/BenW1997` (`assets/icon-github.svg` + `github.com/BenW1997`), `https://www.linkedin.com/in/ben-wong-68b930111` (`assets/icon-linkedin.svg` + `linkedin.com/in/ben-wong-68b930111`). **No phone number.** About: 2–3 sentence paragraph from the spec's objective (solve embedded problems, keep acquiring skills).

- [ ] **Step 2: Write base `styles.css`**

`:root` variables above; header band `background:var(--green-900)`, white name text, `#a3d9b1` subtitle, chips `background:var(--green-700)` color `#d8f3dc` border-radius 999px inline-flex gap 6px padding 4px 12px; chips must not wrap on desktop (flex-wrap allowed on mobile).

- [ ] **Step 3: Verify**

Grep `index.html` for `513` / phone patterns → no matches. Open in browser tool: header renders, 3 chips present with correct labels/hrefs (DOM check).

- [ ] **Step 4: Commit** — `feat: page shell, header, about`

---

### Task 3: Experience timeline

**Files:**
- Modify: `index.html` (fill `<main class="layout">` main column), `styles.css`

**Interfaces:**
- Consumes: 5 logo assets (Task 1), CSS vars (Task 2)
- Produces: markup pattern used by sidebar-education later — `.tl-entry` > `.tl-marker` (line segment + dot) + `.tl-body` (`.tl-logo` box > img, `.tl-head` title/company, `.tl-bullets` ul). Classes: `.timeline`, `.tl-entry`, `.tl-marker`, `.tl-dot`, `.tl-logo`, `.tl-role`, `.tl-meta`, `.tl-bullets`.

- [ ] **Step 1: Write timeline HTML — 5 entries (exact strings from spec):**

1. Fastenal · Embedded Software Engineer · West Chester, OH · Oct 2022–Present · logo `assets/fastenal.png` · bullets (condensed, ~4): C++/bash for Fastbin line; Linux + bare-metal; BLE, LoRa, RFID, IR, Docker, Azure, Balena; Yocto images for Cortex-A7 SOM; OTA A/B partitioning; CI/CD with Jenkins.
2. Honeywell Intelligrated · Software Engineer I · Mason, OH · Apr–Oct 2022 · `assets/honeywell-intelligrated.png` · 1–2 bullets: conveyor system upgrades.
3. ThorDrive · Operational Test Engineer & Mapping Specialist · Cincinnati, OH · Jun 2021–Mar 2022 · `assets/thordrive.png` · bullets: Riegl lidar mapping; computer builds. (Second ThorDrive role Operational Test Specialist, Mar–Jun 2021, listed as a sub-entry or separate entry — builder's call, must show both date ranges.)
4. Ocado Solutions · Robotics Operator · Middletown, OH · Jun 2020–Feb 2021 · `assets/ocado.png` · 1 bullet: ~2,000-bot grid commissioning.
5. Earlier-roles line (no logo, hollow gray dot): `EHMLI Tax & Financial Planning · StarSource — earlier roles`.

- [ ] **Step 2: Write timeline CSS**

Marker column 10px wide, per-entry line segment (`top:0;bottom:-9px` bridging the 9px entry gap; last entry only a 2px stub above its dot), dot 10px `box-sizing:border-box` centered via `left:50%;transform:translateX(-50%)`, `top:2px` (on the title line). Fastenal dot filled `var(--green-700)` with white border; others white with `var(--dot-border)`; earlier-roles dot border neutral. Logo box 32×26 flex-centered, img `max-width/max-height` + `object-fit:contain`. Role title 600 weight dark; meta line muted; bullets tight (line-height ~1.45).

- [ ] **Step 3: Verify geometry at desktop and 360px**

Browser tool, viewport 1280px and 360px: every `.tl-logo` box has identical `left` and `width`; every `.tl-dot` has identical `left` within its entry; the ThorDrive long title wraps inside `.tl-body` with no horizontal overflow (`document.documentElement.scrollWidth <= viewport width`). Logo imgs: computed `object-fit:contain`.

- [ ] **Step 4: Commit** — `feat: experience timeline`

---

### Task 4: Sidebar (skills, education, certifications)

**Files:**
- Modify: `index.html` (sidebar column of `<main class="layout">`), `styles.css`

**Interfaces:**
- Consumes: icon assets (Task 1), `.tl-*` conventions (Task 3), CSS vars (Task 2)
- Produces: `.sidebar`, `.skill-chip` (inline-flex, icon 16px + label), `.edu-row` (logo box 24×24 + text), cert list.

- [ ] **Step 1: Write sidebar HTML**

Skills — two groups with mini-headers: **Languages:** C/C++ (`icon-cpp.svg`), Python (`icon-python.svg`), Java (`icon-java.svg`), SQL (`icon-sqlite.svg`), MATLAB (`icon-matlab.svg`), Verilog, LabVIEW (text chips, no icon). **Tools & platforms:** Docker (`icon-docker.svg`), Azure (`icon-azure.svg`), Jenkins (`icon-jenkins.svg`), Git (`icon-git.svg`), Arduino (`icon-arduino.svg`), Raspberry Pi (`icon-raspberrypi.svg`), Bluetooth (`icon-bluetooth.svg`), plus text chips: Yocto, LoRa, RFID, IR, Linux, FPGA/Quartus, MIPS, oscilloscope/DMM, Balena. Education: `assets/miamioh.png` + `Miami University` + `BS Computer Engineering · minor Computer Science · Dec 2018`. Certifications: OSHA-10 (2021), Scissor Lift (2023), CPR (2022).

- [ ] **Step 2: Write sidebar CSS**

Sidebar `background:var(--sidebar-bg)`, left border `var(--sidebar-border)`, padding; chips wrap with 6px gap, uniform height via `align-items:center`; icon 16×16 (desktop) / 14×14 (mobile); section labels `var(--green-700)`, letter-spacing 1.5px, 700 weight.

- [ ] **Step 3: Verify**

Browser: sidebar chips all same height; icons load (no broken-image: check each `img.complete && img.naturalWidth>0`); education logo box 24×24; at 360px chips wrap without overflow.

- [ ] **Step 4: Commit** — `feat: skills, education, certifications sidebar`

---

### Task 5: Projects row

**Files:**
- Modify: `index.html` (fill `<section id="projects">`), `styles.css`

**Interfaces:**
- Consumes: `icon-arduino.svg`, `icon-bluetooth.svg` (Task 1), card CSS vars (Task 2)

- [ ] **Step 1: Write projects HTML — 4 cards (exact):**

1. Agentic AI Exploration — locally-run AI agents — Summer 2026. 2. Car Head Unit Upgrade — in-car experience — Fall 2019. 3. Autonomous Maze Solver Robot — Arduino Uno, finite-state navigation (`icon-arduino.svg`) — Spring 2017. 4. Bluetooth Security Lock — Arduino Uno, BT + LCD control (`icon-bluetooth.svg`) — Spring 2017.

- [ ] **Step 2: Write projects CSS**

Grid: 4 columns ≥800px, 2 columns 480–799px, 1 column <480px; card `background:var(--card-bg)`, border `var(--card-border)`, radius 6px, equal heights per row (grid default stretch).

- [ ] **Step 3: Verify**

Browser at 1280/700/375px: card counts per row 4/2/1, equal heights, no overflow. Commit — `feat: projects row`.

---

### Task 6: Responsive pass + print stylesheet

**Files:**
- Modify: `styles.css`

**Interfaces:**
- Consumes: all markup (Tasks 2–5)

- [ ] **Step 1: Single breakpoint `@media (max-width:799px)`**

Layout stacks (sidebar below main, full width); logo boxes shrink to 26×22; marker column 8px; chip icons 14px; header chips wrap; projects grid per Task 5.

- [ ] **Step 2: `@media print` rules**

White background, black/dark text; header chips become plain text lines (no fills); timeline line prints as a 1px solid `#999` rule; logo boxes keep fixed size but print `print-color-adjust:exact` for logos only; cards get 1px borders instead of fills; `break-inside:avoid` on entries/cards; hide nothing (all content must print).

- [ ] **Step 3: Verify**

Browser at 375px: single column, `.layout` main and sidebar share the same `left`. Print: generate `print-test.pdf` via `msedge --headless --print-to-pdf=print-test.pdf file:///<repo>/index.html` → file exists and >0 bytes; static review: no `background:` fills required for readability in print rules. Delete `print-test.pdf` after.

- [ ] **Step 4: Commit** — `feat: responsive and print styles`

---

### Task 7: QA, ship, verify live

**Files:**
- Modify: none expected (fixes only if QA fails)

**Interfaces:**
- Consumes: everything above

- [ ] **Step 1: Asset integrity check**

Every `src`/`href` in `index.html` that points to a file resolves to an existing file (script or grep+`ls`). No `http(s)://` URLs except the three contact links (GitHub/LinkedIn) and `mailto:`.

- [ ] **Step 2: Contact href exactness**

Assert exact strings: `mailto:Beennn1@gmail.com`, `https://github.com/BenW1997`, `https://www.linkedin.com/in/ben-wong-68b930111`. Assert `513` appears nowhere.

- [ ] **Step 3: Commit any QA fixes** — `fix: QA corrections` (skip if none)

- [ ] **Step 4: Push to GitHub Pages**

`git push -u origin main`. If auth fails, stop and report — do not retry endlessly.

- [ ] **Step 5: Verify live site**

`fetch https://benw1997.github.io` → 200, body contains `Ben Wong` and `fastenal.png`. Open in browser tool: desktop + mobile widths render as verified locally. Report to user with the live URL; user visually confirms.

---

## Self-review notes

- Spec coverage: header/about (T2), timeline (T3), sidebar (T4), projects (T5), responsive+print (T6), local assets (T1), no-phone/hrefs (T2/T7), palette (T2/T3/T4/T5), alignment rules (T3), commit+push+live verify (T1–T7).
- Review Focus 1→T3 step 3; 2→T3 step 3; 3→T6 step 3; 4→T1 step 2 + T7 step 1; 5→T7 step 2.
- No JS anywhere; verification uses browser-tool DOM checks and file assertions instead of a test framework (none exists for static HTML).