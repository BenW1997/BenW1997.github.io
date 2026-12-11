# Item Links Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Link the résumé's major items — project card titles, employer names, and the university — to their respective webpages, with the check suite pinning every new href.

**Architecture:** Plain `<a href>` anchors wrapping existing name text (phrasing content — valid inside `<summary>`). No CSS changes: bare links already render with the browser-default underline, matching the shipped Link-row links. Each section's check script pins the new anchors, and check-t7's exact external-ref count fails on any unreviewed href.

**Tech Stack:** static HTML/CSS; bash check scripts under `.superpowers/sdd/`; Chromium via eval `browser` for live behavior verification.

**Spec:** `docs/superpowers/specs/2026-12-11-item-links-design.md`

## Global Constraints

- Zero JavaScript, zero external requests at build time, no build step; check-t8 asserts no `<script` in index.html.
- Links same-tab, inherit color (`a { color: inherit }`, styles.css:27); **no new CSS rules**.
- ThorDrive (2 entries) stays unlinked — no live site (thordrive.ai has no A record; thordrive.com is parked "for sale"). EHMLI/StarSource earlier-roles line stays plain.
- Car Head Unit Upgrade title stays plain (no repo). Link rows inside project details stay as-is.
- Employer/university URLs (browser-verified 200): Fastenal → `https://www.fastenal.com`; Honeywell Intelligrated → `https://intelligrated.honeywell.com/us/en`; Ocado Solutions → `https://www.ocadogroup.com`; Miami University → `https://www.miamioh.edu`.
- Commits via eval `commit` namespace (`commit.draft()` → `d.commit(...)`), never `git add`/`git commit`.
- Push: `GIT_TERMINAL_PROMPT=0 git push origin main`. Live verify cache-busted: `https://benw1997.github.io/?v=<timestamp>`.

## Review Focus

- Clicking a title inside `<summary>`: the link must navigate; whether the card also toggles is browser-dependent — verify in Chromium (Task 3), never assume.
- An unreviewed external href on a public résumé — pinned by t7's exact-count allowlist (Task 2).
- A dead ThorDrive link sneaking in — pinned by t3's chk_absent (Task 2).
- Underline look drifting from the shipped Link-row links — no CSS added; visual check in Task 3.

---

### Task 1: Project title anchors + t8 pin

**Files:**
- Modify: `.superpowers/sdd/2026-12-10-project-details/check-t8.sh` (add pin block)
- Modify: `index.html` (3 title anchors inside `<h3 class="project-title">`)

**Interfaces:**
- Produces: 3 title anchors, exact strings pinned by t8:
  - `<a href="https://github.com/BenW1997/File-Browser">Agentic AI Exploration</a>`
  - `<a href="https://github.com/BenW1997/MazeSolver">Autonomous Maze Solver Robot</a>`
  - `<a href="https://github.com/BenW1997/bluetoothlcd">Bluetooth Security Lock</a>`

- [ ] **Step 1: Add the failing pin to check-t8.sh**

After the existing `for u in 'BenW1997/File-Browser' …` loop, add:

```bash
for t in '<a href="https://github.com/BenW1997/File-Browser">Agentic AI Exploration</a>' \
         '<a href="https://github.com/BenW1997/MazeSolver">Autonomous Maze Solver Robot</a>' \
         '<a href="https://github.com/BenW1997/bluetoothlcd">Bluetooth Security Lock</a>'; do
  n=$(cnt index.html "$t"); [ "$n" -eq 1 ] || { echo "FAIL: title anchor '$t' count $n, want 1"; fail=1; }
done
```

- [ ] **Step 2: Run t8 to verify it fails**

Run: `bash .superpowers/sdd/2026-12-10-project-details/check-t8.sh | tail -3`
Expected: FAIL lines for the 3 missing title anchors.

- [ ] **Step 3: Wrap the 3 title texts in anchors in index.html**

Card 1: `<h3 class="project-title">Agentic AI Exploration</h3>` → `<h3 class="project-title"><a href="https://github.com/BenW1997/File-Browser">Agentic AI Exploration</a></h3>`
Card 3: keep the `<img>` outside the anchor; wrap only the text: `<h3 class="project-title"><img src="assets/icon-arduino.svg" alt="" width="16" height="16"><a href="https://github.com/BenW1997/MazeSolver">Autonomous Maze Solver Robot</a></h3>`
Card 4: same pattern, `assets/icon-bluetooth.svg` + `<a href="https://github.com/BenW1997/bluetoothlcd">Bluetooth Security Lock</a>`
Car Head Unit Upgrade: unchanged.

- [ ] **Step 4: Run t8 to verify it passes; run t7 (unchanged — title anchors reuse existing repo URLs, dedupe keeps count at 5)**

Run: `bash .superpowers/sdd/2026-12-10-project-details/check-t8.sh | tail -1` → `TASK8 CHECK: PASS`
Run: `bash .superpowers/sdd/2026-12-09-resume-site/check-t7.sh | tail -1` → `TASK7 CHECK: PASS`

- [ ] **Step 5: Commit**

```js
const d = await commit.draft({ agents: "self" });
await d.commit("feat: project card titles link to their repos", ["- Click a title to jump straight to the repo page; Link rows unchanged."]);
```

---

### Task 2: Employer + university anchors + t3/t4/t7 pins

**Files:**
- Modify: `.superpowers/sdd/2026-12-09-resume-site/check-t3.sh` (add chk_absent helper + employer pins)
- Modify: `.superpowers/sdd/2026-12-09-resume-site/check-t4.sh` (add university pin)
- Modify: `.superpowers/sdd/2026-12-09-resume-site/check-t7.sh` (external set 5 → 9, allowlist +4)
- Modify: `index.html` (3 employer anchors in `p.tl-meta`, 1 university anchor in `p.edu-school`)

**Interfaces:**
- Produces: 4 anchors, exact strings:
  - `<a href="https://www.fastenal.com">Fastenal</a>` (tl-meta, Fastenal entry)
  - `<a href="https://intelligrated.honeywell.com/us/en">Honeywell Intelligrated</a>` (tl-meta, Honeywell entry)
  - `<a href="https://www.ocadogroup.com">Ocado Solutions</a>` (tl-meta, Ocado entry)
  - `<a href="https://www.miamioh.edu">Miami University</a>` (edu-school)

- [ ] **Step 1: Add failing pins to t3, t4, t7**

t3 — add helper next to `chk`/`cnt`: `chk_absent() { if grep -qF -- "$2" "$1"; then echo "FAIL [$3]: '$2' unexpectedly in $1"; fail=1; fi; }`, then pins:

```bash
chk index.html '<a href="https://www.fastenal.com">Fastenal</a>' "fastenal link"
chk index.html '<a href="https://intelligrated.honeywell.com/us/en">Honeywell Intelligrated</a>' "honeywell link"
chk index.html '<a href="https://www.ocadogroup.com">Ocado Solutions</a>' "ocado link"
chk_absent index.html 'href="https://thordrive' "thordrive stays unlinked (no live site)"
```

t4 — pin: `chk index.html '<a href="https://www.miamioh.edu">Miami University</a>' "miamioh link"`

t7 — change `-ne 5` → `-ne 9`, update the comment to "2 contact profiles + 3 project repos + 3 employers + 1 university", and extend the allowlist:

```bash
bad=$(echo "$ext" | grep -vF -e "https://github.com/BenW1997" -e "https://www.linkedin.com/in/ben-wong-68b930111" \
  -e "https://www.fastenal.com" -e "https://intelligrated.honeywell.com" \
  -e "https://www.ocadogroup.com" -e "https://www.miamioh.edu" || true)
```

- [ ] **Step 2: Run t3, t4, t7 to verify they fail**

Expected: FAIL — missing anchors; t7 reports 5 external refs, want 9.

- [ ] **Step 3: Wrap the name text in anchors in index.html**

tl-meta lines — wrap only the company name; ` · location · dates` stays plain text:
- `<p class="tl-meta">Fastenal · West Chester, OH · Oct 2022–Present</p>` → `<p class="tl-meta"><a href="https://www.fastenal.com">Fastenal</a> · West Chester, OH · Oct 2022–Present</p>`
- Honeywell entry → `<a href="https://intelligrated.honeywell.com/us/en">Honeywell Intelligrated</a> · Mason, OH · Apr–Oct 2022`
- Ocado entry → `<a href="https://www.ocadogroup.com">Ocado Solutions</a> · Middletown, OH · Jun 2020–Feb 2021`
- ThorDrive entries (both): unchanged.
- `<p class="edu-school">Miami University</p>` → `<p class="edu-school"><a href="https://www.miamioh.edu">Miami University</a></p>`

- [ ] **Step 4: Run t3, t4, t7 to verify they pass**

Expected: `TASK3 CHECK: PASS`, `TASK4 CHECK: PASS`, `TASK7 CHECK: PASS`.

- [ ] **Step 5: Commit**

```js
const d = await commit.draft({ agents: "self" });
await d.commit("feat: employer names and university link to their sites", ["- Fastenal, Honeywell Intelligrated, Ocado Solutions, Miami University.", "- ThorDrive unlinked: no live website (verified dead/parked)."]);
```

---

### Task 3: Full verification, ship, live proof

**Files:** none (verification + deploy only)

**Interfaces:** consumes Tasks 1–2 anchors.

- [ ] **Step 1: Full suite t1–t8 green**

Run: `for i in 1 2 3 4 5 6 7; do bash .superpowers/sdd/2026-12-09-resume-site/check-t$i.sh | tail -1; done; bash .superpowers/sdd/2026-12-10-project-details/check-t8.sh | tail -1`
Expected: 8 × PASS.

- [ ] **Step 2: Push**

Run: `GIT_TERMINAL_PROMPT=0 git push origin main` (auth fail → stop and report).

- [ ] **Step 3: Live deploy poll**

Poll `https://benw1997.github.io` every 5s until `<a href="https://www.fastenal.com">Fastenal</a>` appears (expect ~30–40s).

- [ ] **Step 4: Browser live verification (cache-busted URL `?v=<timestamp>`)**

- Title click: expand card 1 is NOT needed — click the title anchor directly; assert `page.url()` becomes `https://github.com/BenW1997/File-Browser`; record whether the card also toggled (browser behavior — report, don't assume).
- Employer/edu hrefs: evaluate that the 4 anchors exist with correct hrefs and are visible.
- No horizontal overflow at 1280 and 375.

- [ ] **Step 5: Ledger append**

Append a completion entry to `.superpowers/sdd/2026-12-10-project-details/progress.md`: what shipped, checks run + results, ThorDrive skip reason, commit shas.