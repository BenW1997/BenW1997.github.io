# Project Details Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Give the four project cards native inline expansion (`<details>`/`<summary>`) with a fixed four-row scaffolded detail interior, closed-state geometry unchanged, zero JS, and no push until Ben's content replaces the TODO placeholders.

**Architecture:** Each `.project-card` article keeps its role; inside it a `<details class="project-disclosure">` holds a `<summary class="project-summary">` (title h3 + one-liner and date as block-styled spans) and a `<div class="project-detail">` with four scaffold sections (What I built / Tech / Outcome / Link). Summary stays a flex column with `desc flex:1` so the date stays bottom-aligned exactly as today; the disclosure marker is a custom `::before` glyph because a flex summary loses the native marker.

**Tech Stack:** HTML5 + CSS (existing site), native `<details>`, bash check scripts in the SDD workspace, Edge headless for the print check, browser tool for DOM checks.

**Spec:** `docs/superpowers/specs/2026-12-10-project-details-design.md`

## Global Constraints

- Zero JavaScript, zero external requests, no build step (existing site contract).
- `<summary>` content model is phrasing + one heading: title `h3` plus `span.project-desc` / `span.project-meta` with `display:block` — never `p`/`div` inside summary.
- Closed-state card geometry must match the pre-change baseline exactly (card, desc, meta rects; title may gain the marker glyph — that is the intended new affordance).
- Palette: marker + h4 labels `var(--green-700)` (#2d6a4f); scaffold placeholders dashed `var(--sidebar-border)`, muted `#7a857e`.
- **Do NOT push to origin in Task 1.** The live site keeps today's clean cards until Ben fills in content (Task 2 gate).
- Commits via the eval `commit` namespace only (`commit.draft()` → `d.commit(subject, body)`); never raw `git add`/`git commit`.
- Check scripts: bash, in `.superpowers/sdd/2026-12-10-project-details/`, run from repo root, exit 0 = PASS.

## Review Focus

1. **Closed-state drift:** the details conversion adds UA margins/indent or breaks the date's bottom alignment → Task 1 step: capture pre-change card/desc/meta rects at 1280 + 375, re-capture after, assert identical within 0.5px.
2. **Invalid summary content:** a block element inside `<summary>` renders but breaks validators and Ben's later edits → Task 1 check-t8 asserts no `p`/`div` between `<summary>` and `</summary>`.
3. **Keyboard access:** a reasonable person expects Tab → Enter/Space to toggle → Task 1 browser step focuses the summary and presses Enter, asserting `details.open` flips.
4. **Grid integrity with a card open:** expanded card stretches its row at 4/2/1-column widths without overflow → Task 1 browser step opens one card at 1280/700/375 and asserts no overflow.
5. **Print stays compact:** closed cards print summary-only; the marker glyph should not print → Task 1 print step (Edge headless PDF > 0 bytes) + static check that `@media print` hides `.project-title::before`.
6. **TODOs never reach the public site:** pushing the scaffold would show placeholder text to visitors → Task 2 gate step asserts zero `TODO`/`project-scaffold`/`chip-placeholder` tokens in index.html before any push.

---

### Task 1: Expandable project cards (markup + styles + checks)

**Files:**
- Modify: `index.html` (projects section, current lines 218–244)
- Modify: `styles.css` (append disclosure rules; one print line)
- Create: `.superpowers/sdd/2026-12-10-project-details/check-t8.sh`
- Create: `.superpowers/sdd/2026-12-10-project-details/progress.md` (ledger)

**Interfaces:**
- Consumes: existing `.project-card`, `.project-title` (flex row, 16px icon), `.project-desc` (`flex:1`), `.project-meta`, `.skill-chip`, palette vars `--green-700`, `--card-border`, `--sidebar-border`.
- Produces: `.project-disclosure`, `.project-summary`, `.project-detail`, `.project-scaffold`, `.skill-chip-row`, `.chip-placeholder` classes; `check-t8.sh` consumed by Task 2's suite run.

- [ ] **Step 1: Initialize workspace + write the failing check**

Create `.superpowers/sdd/2026-12-10-project-details/` with `progress.md` (format: one line per ruling/completion, see the 2026-12-09 ledger). Write `check-t8.sh` exactly:

```bash
#!/usr/bin/env bash
# check-t8: project details scaffold (markup + styles).
set -u
cd "C:/Users/Gaming/Documents/AI_test/BenW1997.github.io" || exit 1
fail=0
chk_absent() { if grep -qF -- "$2" "$1"; then echo "FAIL [$3]: '$2' unexpectedly in $1"; fail=1; fi; }
chkr() { if grep -qE -- "$2" "$1"; then :; else echo "FAIL [$3]: /$2/ not in $1"; fail=1; fi; }
cnt() { grep -cF -- "$2" "$1"; }
[ -s index.html ] && [ -s styles.css ] || { echo "FAIL: files missing"; exit 1; }

for t in '<details class="project-disclosure">' '<summary class="project-summary">' 'class="project-detail"'; do
  n=$(cnt index.html "$t"); [ "$n" -eq 4 ] || { echo "FAIL: '$t' count $n, want 4"; fail=1; }
done
n=$(cnt index.html 'class="project-scaffold"'); [ "$n" -ge 9 ] || { echo "FAIL: scaffold placeholders $n, want >=9"; fail=1; }
for h in 'What I built' 'Tech' 'Outcome' 'Link'; do
  n=$(cnt index.html "<h4>$h</h4>"); [ "$n" -eq 4 ] || { echo "FAIL: h4 '$h' count $n, want 4"; fail=1; }
done
n=$(cnt index.html 'chip-placeholder'); [ "$n" -eq 4 ] || { echo "FAIL: chip-placeholder $n, want 4"; fail=1; }
n=$(cnt index.html 'TODO(ben)'); [ "$n" -eq 4 ] || { echo "FAIL: TODO(ben) comments $n, want 4"; fail=1; }
chk_absent index.html '<script' "no JS"
if awk '/<summary/{f=1;next} /<\/summary>/{f=0} f' index.html | grep -qE '<(p|div)\b'; then
  echo "FAIL: block element inside summary"; fail=1
fi
chkr styles.css 'project-disclosure[[:space:]]*\{[[:space:]]*display:[[:space:]]*flex' "disclosure flex"
chkr styles.css '\.project-title::before' "custom marker"
chkr styles.css 'project-disclosure\[open\]' "open marker state"
chkr styles.css 'chip-placeholder' "placeholder chip"
chkr styles.css 'project-scaffold[[:space:]]*\{[^}]*dashed' "scaffold dashed"
chkr styles.css 'project-title::before[[:space:]]*\{[[:space:]]*display:[[:space:]]*none' "marker hidden in print"

if [ $fail -eq 0 ]; then echo "TASK8 CHECK: PASS"; else echo "TASK8 CHECK: FAIL"; fi
exit $fail
```

Run: `bash .superpowers/sdd/2026-12-10-project-details/check-t8.sh`
Expected: FAIL (nothing exists yet).

- [ ] **Step 2: Capture the closed-state baseline**

Browser tool, `file:///C:/Users/Gaming/Documents/AI_test/BenW1997.github.io/index.html`, at 1280×900 and 375×800: for each of the 4 `.project-card` elements record `{card: rect, desc: rect, meta: rect}` (getBoundingClientRect). Save both viewports to `.superpowers/sdd/2026-12-10-project-details/baseline-closed.json`. Title rect is excluded on purpose — the marker glyph is a new intended affordance.

- [ ] **Step 3: Implement the markup**

Replace the four `<article class="project-card">` blocks (current index.html lines 221–242) with this exact skeleton, one per project:

```html
<article class="project-card">
  <details class="project-disclosure">
    <summary class="project-summary">
      <h3 class="project-title"><img src="assets/icon-arduino.svg" alt="" width="16" height="16">Autonomous Maze Solver Robot</h3>
      <span class="project-desc">Arduino Uno robot that solves mazes using finite-state navigation.</span>
      <span class="project-meta">Spring 2017</span>
    </summary>
    <!-- TODO(ben): replace the scaffold blocks below; delete rows you don't need. -->
    <div class="project-detail">
      <h4>What I built</h4>
      <p class="project-scaffold">TODO — 2–3 sentences: what you built, how it works.</p>
      <h4>Tech</h4>
      <div class="skill-chip-row"><span class="skill-chip chip-placeholder">TODO tech</span></div>
      <h4>Outcome</h4>
      <p class="project-scaffold">TODO — one line: result or lesson.</p>
      <h4>Link</h4>
      <p class="project-scaffold">TODO — repo or demo URL, or delete this row.</p>
    </div>
  </details>
</article>
```

Per-project content (titles/descs/dates/icons stay byte-identical to current):

| # | Title | Icon | Desc | Meta |
|---|-------|------|------|------|
| 1 | Agentic AI Exploration | none | Exploration of locally-run AI agents — building and experimenting with autonomous agent workflows. | Summer 2026 |
| 2 | Car Head Unit Upgrade | none | Upgraded the car head unit for a better in-car experience. | Fall 2019 |
| 3 | Autonomous Maze Solver Robot | `assets/icon-arduino.svg` | Arduino Uno robot that solves mazes using finite-state navigation. | Spring 2017 |
| 4 | Bluetooth Security Lock | `assets/icon-bluetooth.svg` | Arduino Uno security lock with Bluetooth and LCD control. | Spring 2017 |

- [ ] **Step 4: Implement the styles**

Append to `styles.css` (order matters — `.chip-placeholder` must come after `.skill-chip` to win the cascade):

```css
/* ===== project disclosure ===== */

.project-disclosure { display: flex; flex-direction: column; flex: 1; }

.project-summary {
  display: flex;
  flex-direction: column;
  flex: 1;
  list-style: none;
  cursor: pointer;
}
.project-summary::-webkit-details-marker { display: none; }
.project-summary:focus-visible { outline: 2px solid var(--green-700); outline-offset: 2px; border-radius: 4px; }

.project-disclosure .project-title::before { content: "▸"; color: var(--green-700); }
.project-disclosure[open] .project-title::before { content: "▾"; }

.project-summary .project-desc, .project-summary .project-meta { display: block; }

.project-detail {
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px solid var(--card-border);
}
.project-detail h4 { margin: 12px 0 4px; font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.04em; color: var(--green-700); }
.project-detail h4:first-child { margin-top: 0; }
.project-detail p { margin: 0; font-size: 12.5px; color: #444; line-height: 1.45; }
.project-scaffold { border: 1px dashed var(--sidebar-border); padding: 8px 10px; color: #7a857e; }
.skill-chip-row { display: flex; flex-wrap: wrap; gap: 6px; }
.chip-placeholder { border: 1px dashed var(--sidebar-border); background: none; color: #7a857e; }

@media print {
  .project-title::before { display: none; }
}
```

- [ ] **Step 5: Run the check to GREEN**

Run: `bash .superpowers/sdd/2026-12-10-project-details/check-t8.sh`
Expected: `TASK8 CHECK: PASS`.

- [ ] **Step 6: Verify closed-state baseline + interactions**

Browser tool:
- Re-capture card/desc/meta rects at 1280 + 375; assert equal to `baseline-closed.json` within 0.5px (title excluded).
- Click the first summary → `details.open === true` and `.project-detail` visible; click again → closed.
- Focus first summary, press Enter → `open` flips (keyboard access).
- Open one card at 1280, 700, 375: grid fits (`scrollWidth <= innerWidth`), row stretches without breaking siblings.
- All images still load (`complete && naturalWidth > 0`); no global overflow at 375.

- [ ] **Step 7: Print check**

Regenerate the print PDF (Edge headless, `--no-sandbox --user-data-dir=<temp>`, absolute output path), assert > 0 bytes, delete the PDF. Static: `@media print` hides the marker glyph (already asserted by check-t8).

- [ ] **Step 8: Commit + ledger**

Commit via the commit namespace: `feat: expandable project cards with scaffolded details` (body: native details/summary, four-row scaffold, closed-state geometry verified against baseline, no push until content filled). Then `task-done` with this task's BASE (from `task-start`) and test `bash <ws>/check-t8.sh`.

---

### Task 2: Review gate + ship after content fill

**Blocked until Ben fills in the project details.** Steps run in order; any gate failure stops the task.

**Files:**
- Modify: `index.html` (Ben's content edits — he fills the scaffold in his editor)
- Test: `.superpowers/sdd/2026-12-10-project-details/check-t8.sh` + suite t1–t8

**Interfaces:**
- Consumes: Task 1's committed scaffold.
- Produces: live site with real project details; updated ledger.

- [ ] **Step 1: Whole-branch review of the scaffold**

Fresh reviewer subagent (code-reviewer.md template) over the Task 1 commit range. Fix any Critical/Important findings in one TDD-verified pass; ledger Minors as deferred.

- [ ] **Step 2: Content gate (never push placeholders)**

Ben's edits must be in the working tree. Run:

```bash
grep -cE 'TODO|project-scaffold|chip-placeholder' index.html   # must be 0
```

If > 0: STOP, report which placeholders remain, do NOT push. (Ben fills them in his editor; no tooling.)

- [ ] **Step 3: Commit Ben's content + full suite**

Commit the content edits via the commit namespace: `feat: project details content` (Ben-authored). Run suite `check-t1.sh`…`check-t8.sh`; all must PASS.

- [ ] **Step 4: Push + live verify**

`GIT_TERMINAL_PROMPT=0 git push origin main` (auth fail → stop and report, no endless retries). Poll `https://benw1997.github.io` until 200 with `project-disclosure` in the body. Browser-verify live at 1280 + 375: a card expands, no TODO text anywhere, all images load, no overflow.

- [ ] **Step 5: Ledger + finish**

`task-done` for Task 2. Ledger the rulings. Then the standard finish (finishing-a-development-branch): work is on `main`, pushed, live — report to Ben with the live URL.

---

## Self-review notes

- Spec coverage: inline expansion (T1 steps 3–4); closed-state invariant (T1 steps 2/6); summary validity (check-t8 awk assertion); keyboard access (T1 step 6); grid integrity (T1 step 6); print compact (T1 step 7 + print CSS line); scaffold discoverability (TODO(ben) comments, check-t8); no-push-until-filled (Global Constraints + T2 step 2).
- Review Focus 1→T1 step 6; 2→T1 check-t8; 3→T1 step 6; 4→T1 step 6; 5→T1 step 7; 6→T2 step 2.
- No JS anywhere; verification uses check scripts + browser DOM checks (same pattern as the 2026-12-09 plan).
- Task 2 is intentionally blocked on Ben's content — the plan is complete; execution pauses at the gate.