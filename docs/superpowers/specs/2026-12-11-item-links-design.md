# Item links — design (short)

Date: 2026-12-11 · Status: approved by Ben in chat ("Yeah go ahead with that and also add the links for those other items")

## Intent

Ben's résumé site should let readers click through from the major items to their
respective webpages: project card titles → each project's repo; experience company
names → employer sites; education → the university. Zero JS, zero new external
requests at build time, no build step — links are plain `<a href>`.

## Scope

1. **Project card titles** (approved design): wrap each title's text in
   `<a href="repo">` inside the `<h3 class="project-title">`. Three repos:
   File-Browser (Agentic AI Exploration), MazeSolver (Autonomous Maze Solver
   Robot), bluetoothlcd (Bluetooth Security Lock). Car Head Unit Upgrade has no
   repo — stays plain text. The Link rows inside the expanded details stay as-is.
2. **Experience company names** (Ben: "also add the links for those other
   items"): wrap the company name at the start of each `p.tl-meta` in
   `<a href="employer">`. Location/date text after it stays plain.
3. **Education**: wrap "Miami University" in `p.edu-school` in
   `<a href="https://www.miamioh.edu">`.

### Skipped (flagged to Ben, not silently dropped)

- **ThorDrive (2 entries)**: no live website exists to link. thordrive.ai — the
  official domain per search + PitchBook — has no A record (NOERROR, parked at
  onlydomains.com); thordrive.com is a GoDaddy "for sale" page. Linking either
  would put a dead link on a public résumé. Fallback available if Ben wants:
  linkedin.com/company/thordrive.
- **EHMLI Tax & Financial Planning · StarSource** (earlier-roles line): no single
  clear employer site; stays plain text.

## URL verification (browser-verified, real Chromium)

| Item | URL | Result |
|------|-----|--------|
| Fastenal | https://www.fastenal.com | 200 |
| Honeywell Intelligrated | https://intelligrated.honeywell.com/us/en | 200 — "Warehouse Automation Full Systems Integrator \| Intelligrated" |
| Ocado Solutions | https://www.ocadogroup.com | 200 — "Technology & Automation of Online Grocery and Beyond \| Ocado Group" |
| Miami University | https://www.miamioh.edu | 200 — "Miami University" |
| ThorDrive | thordrive.ai / thordrive.com | dead / parked — skipped |

curl got bot-blocked (403) on fastenal.com; the browser check supersedes it.

## Design decisions (my calls, per site conventions)

- Anchor wraps only the name text; icons inside titles (cards 3, 4) stay outside
  the anchor. `<a>` is phrasing content — valid inside `<summary>` (t8's awk
  gate only forbids p/div there).
- Look: browser-default underline, same as the existing Link-row URLs (the site
  sets no text-decoration for bare links). Zero new CSS, consistent with what
  Ben already approved for titles.
- Same-tab navigation (matches contact chips). No target="_blank".
- Link rows inside project details stay — redundant with the title link but
  harmless; removing Ben's content needs his say-so.

## Check updates

- **check-t7**: external-ref set 5 → 9 (title anchors reuse the 3 repo URLs, so
  dedupe keeps them; +4 new: fastenal, intelligrated.honeywell, ocadogroup,
  miamioh). Allowlist gains the 4 patterns; count assertion updated.
- **check-t8**: pin the 3 title anchors (exact `<a href="repo">Title</a>`
  strings, count 1 each).
- **check-t3**: pin the 3 employer anchors; pin ThorDrive stays unlinked
  (chk_absent `href="https://thordrive`). Existing substring checks pass
  unchanged (names stay contiguous inside anchors).
- **check-t4**: pin the miamioh.edu anchor. Existing checks pass unchanged.

## Behavior to verify (not assumed)

Clicking a title inside `<summary>`: expect the link to win and navigate;
whether the card also toggles is browser-dependent — test in Chromium and
report. Expansion remains via the description/marker area.

## Ship plan

Suite t1–t8 all PASS → commit (commit namespace) → push → live browser verify
(cache-busted URL): title click navigates to repo, employer/edu hrefs correct,
no overflow → append ledger → report naming checks run.