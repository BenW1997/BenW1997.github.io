# Project details — design (short)

Date: 2026-12-10 · Status: awaiting approval · Supersedes: nothing (additive change to the shipped resume site)

## Intent & why

The site is tailored to engineering hiring managers. Ben likes the current clean look but wants the four project cards to **open up and show more detail**, so a manager digging in can see depth without leaving the page. Ben will fill in the project content himself — this change scaffolds the structure.

## Goals

- Each project card expands/collapses inline (screen affordance).
- Fixed four-part interior so any manager can scan fast: **What I built / Tech / Outcome / Link**.
- Closed state stays visually identical to today (title, one-liner, date) — the 30-second scan is preserved.
- Scaffold content with clearly-marked placeholders Ben fills in; structure self-documenting.
- Zero JavaScript, zero external requests, no build step (existing contract).

## Non-goals

- No separate project pages, no JS accordion, no redesign of header/timeline/sidebar.
- No analytics/SEO/og:image work (separate future conversation).
- No print expansion (see Print below).

## Constraints

- Existing palette, type scale, chip styling; mobile (≤799px) and print already verified.
- `<summary>` content model is phrasing + optional heading — the closed-state one-liner and date go in as block-styled spans, not `<p>`/`<div>`, to stay valid.
- GitHub Pages static hosting; Ben edits `index.html` directly and refreshes (no tooling).

## Approaches

1. **Native `<details>`/`<summary>` (chosen)** — zero JS, keyboard- and screen-reader-friendly by default, prints sensibly (closed cards print compact). Trades off: default disclosure marker styling needs a light touch.
2. JS accordion — rejected: breaks the no-JS contract for zero gain.
3. Separate project pages — rejected: "open up" means staying on the page; adds files and navigation for four short entries.

## Markup

`<article class="project-card">` keeps its role; inside it:

```html
<details class="project-disclosure">
  <summary class="project-summary">
    <h3 class="project-title">[icon] Title</h3>
    <span class="project-desc">[one-liner — unchanged]</span>
    <span class="project-meta">[date]</span>
  </summary>
  <div class="project-detail">
    <h4>What I built</h4>
    <p class="project-scaffold">TODO — 2–3 sentences</p>
    <h4>Tech</h4>
    <div class="skill-chip-row">[placeholder chips]</div>
    <h4>Outcome</h4>
    <p class="project-scaffold">TODO — one line</p>
    <h4>Link</h4>
    <p class="project-scaffold">TODO — repo/demo URL, or delete this row</p>
  </div>
</details>
```

Summary spans get `display:block` via CSS (valid phrasing, block rendering). Titles keep their existing icons (arduino/bluetooth on the two 2017 projects).

## Styling

- `summary`: `cursor:pointer`, list-style kept but marker tinted `var(--green-700)`; hover/focus visible.
- Expanded sections reuse existing type scale; `h4` labels in accent color, small-caps-ish like section labels.
- `.project-scaffold`: dashed 1px border, muted text — obviously a placeholder to replace.
- Tech placeholder chips reuse `.skill-chip` (border-only variant so empty chips read as placeholders).
- Expanded card in the grid: row stretches (existing `stretch` behavior); no layout change when closed.

## Print

Closed `<details>` print the summary only → printed resume stays compact (agreed direction). An opened card prints expanded (WYSIWYG) — acceptable, no print-specific rules needed; verify during implementation.

## Testing

- `check-t8.sh`: 4 `<details>` + 4 `<summary>`, 4 scaffold blocks × 4 rows each, no `<script>` anywhere, existing t1–t7 still pass.
- Browser: click/Enter expands and collapses at 1280 and 375; closed geometry unchanged vs current; no overflow; all images still load.

## Decisions

- **Ben's:** scaffold skeleton for the 4 projects; he fills content himself.
- **Builder's (mine):** print stays compact; marker tint; placeholder chip variant; comment density in the scaffold HTML.

## Left to the builder

Exact marker styling, whether placeholder tech chips ship empty or seed obvious fakes (e.g. `TODO`), and the wording of in-HTML guidance comments.