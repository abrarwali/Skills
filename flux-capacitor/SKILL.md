---
name: flux-capacitor
description: "Use this skill whenever someone designs or proposes a system, service, migration or flow change and wants it explained visually: an interactive architecture page with a clickable diagram, numbered flows that light up their boxes and arrows, a panel that explains each box (what it is, why it exists, what it talks to), step-by-step flow cards, a glossary, today-vs-proposed decision cards, and a review mode where readers mark Agree / Disagree / Discuss later and copy their review as Markdown. Trigger on 'make an architecture page', 'draw the architecture', 'explain this design visually', 'diagram this with explanations', 'HTML page like the settings one', 'review these HLD / LLD / ADR docs on the page', or when an architecture or HLD/LLD discussion would be clearer as a picture the team can click through. Not for finalizing an OpenSpec change before coding (requirements, build plan, round trip): that is artifact-design-review. Copies the layout of template.html; never copies another page's content."
---

# Skill: Flux Capacitor — Architecture Explainer Page

**Intent:** One self-contained HTML page that lets a reader understand a design without reading the docs:
a picture of the parts, numbered flows through them, plain words for every box and step, and the decisions
with today vs proposed. The reader clicks instead of scrolling. The team can review it in the page.

**Which skill:** this one explains a system's architecture (parts, flows, decisions against today) for a team
to click through and review. To present an OpenSpec change for sign-off before coding (requirements → plan →
build plan → round trip), use `artifact-design-review`; its page has no review controls, by design.

The failures this exists to prevent, seen in earlier pages:
- Boxes whose text overflowed, arrows that crossed labels or ran through boxes.
- A picture with no words: readers could not tell what a box was or why it existed.
- Flows described only in prose, so nobody could see which parts a flow touches.
- Internal names with no glossary, and claims with no source.

---

## 1. Context & Discovery

Before drawing, collect from the design docs, code or the conversation (never invent):
- **Parts:** every service, worker, queue, database, outside caller and removed/old part. For each: one-line
  name, a short sub-line, *what it is*, *why it exists*, *what it talks to*.
- **Connections:** who calls whom and how: a call or DB access, a message, or today's path / future.
- **Flows:** the 3-12 things that happen (a read, a write, an event, a rollout). For each: when it starts,
  the path, numbered steps, how it ends, what happens if it fails, what is still open.
- **Decisions** (only if the page compares with today): per choice, today, the problem, the proposal, the
  gain, a real example with its source, an open question, a verdict (keep / change / drop / open) and how
  much today hurts (high / med / low).
- **Design docs** (HLD, LLD, ADR, spec, other `.md`), when the user wants them reviewed: read each one in full.
  Note its type, status, path, a one-line summary, its `##` headings, and which boxes, flows and decision
  cards it covers.
- **Terms** the reader may not know.
- **Sources:** docs, commits and queries behind the facts, with dates, for the footer.

If the user hasn't said whether the page needs decision cards or only the diagram, use the diagram tab, and add
the cards only when today-vs-proposed exists.

---

## 2. Logic / Classification

### Page shape (fixed by `template.html`)
- Title row with a theme button (Auto / Light / Dark). Sticky top bar with tabs, search (`/` focuses it),
  a verdict filter, Review mode with a "Reviewed x / y" pill and an "Unreviewed only" filter,
  "Copy my review as Markdown", "Clear my review" (asks for a second click).
- **Design tab:** a lead sentence (what is proposed, in one line) → "Words used on this page" (collapsed) →
  the diagram with a side panel (flow list, the open flow with a Prev / Next stepper, the clicked box) →
  a legend → optional tables → "Flows" cards grouped by kind.
- **Decision tab:** sections of cards: header (id, title, verdict chip, risk chip), Today | Proposed columns,
  Problem (red) and Gain (green), Example with source, Ask, "In the design" links back to the boxes and
  flows that name the card, and in review mode the Agree/Disagree/Discuss bar. Flow cards get the same bar.
- **Design docs tab** (optional, `DOCS` + a tab returning `docsHtml()`): one index card per doc with type,
  status, path link, summary, its sections, a checklist for its type (✓ / ✗ per item), the findings under it
  (severity, section, checklist item, text, fix) and "In the design" links. In review mode readers mark the
  doc and each finding; both go into the progress count and the export. Type pills filter the docs.
- Optional extra tabs: a second diagram, a catalog table, a "tables today" list. Each tab is a function
  returning HTML. Cross-links use `<a class="go" href="?tab=<id>#<card or element id>">`, or a diagram
  state: `?tab=a&dg=<diagram id>&flow=2&step=1&node=wrk`. The address bar keeps this state, so any view
  can be shared as a link.
- The engine adds by itself: glossary tooltips on the first use of each term in a card or panel, kind
  icons on boxes, an amber dot on a box linked to an open decision, flow preview on hover, pan and zoom
  (Ctrl + scroll or trackpad pinch, mouse drag, − / + / Reset; on phones the picture starts full size and
  scrolls sideways), ← / → to step, Esc to clear. The side panel sits left of
  the picture from 1024 px and can be hidden; below that it sits under the picture.

### Reviewing design docs
Only when the page has a Docs tab. The doc stays in its file; the page shows an index card and the findings.
- Go through **every item** of the checklist for the doc's type (`CHECKS` in the engine: ADR, HLD, LLD, Spec,
  Other). A ✓ on the page claims the item was checked, so never leave one unchecked.
- Check each doc against the others and against the diagram: a box with no doc, a doc naming a part the
  diagram lacks, two docs that disagree, an ADR that tells history instead of the current state.
- One finding per problem: `{id, sec, check, sev, t, fix}`. `sec` is one of the doc's `sections`, `check` a
  key of its checklist, `sev` high (wrong or unsafe) / med (missing) / low (wording). Say what is wrong in
  the doc's own terms, then a concrete fix. Quote numbers and names.
- Only verified findings. If a claim needs code or data you have not read, write it as a question in `t`
  and use `sev: "low"`, or leave it out.
- Finding ids (`F1`, `F2`...) are unique on the page and never reused between versions.

### Box kinds (`k`) — pick by role, not by taste
| k | Use for |
|---|---|
| `svc` | Parts of the thing being designed |
| `ext` | Other services and callers that exist |
| `core` | The existing main system |
| `msg` | Queues, topics, streams (NATS, Kafka) |
| `db` | Databases and tables |
| `old` | Today's part that goes away |
| `fut` | Future or not yet decided |
| `note` | A plain note box |
| `framesvc` / `framecore` / `framedb` | A frame around a group of boxes (drawn under them; title at the bottom with `tb: true`) |

### Arrow kinds (`c`)
`ln` call or database access (solid) · `lm` message (amber, dashed) · `lf` today's path or future (grey, dashed).
The legend lists only the kinds used.

### Layout rules (the diagram is hand-placed in viewBox units)
- Band labels on the left (`bands`, x = 20), boxes from x ≈ 130. Standard box 195 × 80, gap 14; queues and
  small parts 160 × 60. Rows about 120 apart. Callers on top, the designed service in the middle, data at
  the bottom.
- Set `w`/`h` of the diagram to the used area plus about 40, so it has no empty side.
- Arrows anchor to boxes: `from: "api:bottom", to: "db:top-105"` (side `top|bottom|left|right`, optional
  `+/-` offset along the side). The engine draws a straight, L or Z route. Add `via: [[x, y], ...]` to send
  it around something. A raw point list `d: [[x, y], ...]` still works for odd shapes.
- Never through a box or a label. Use a separate x or y for each parallel line (at least 10 apart). The
  label (`l`) goes beside the longest segment by itself; set `lx`, `ly` (and `a: "end"`) to move it.
- Flow badges: `{edge: "<arrow id>", t: "1"}` puts the badge 22 px along that arrow (`at` changes the
  distance), or `[x, y, "1"]` by hand. Put it on the first arrow of its flow. One badge may hold several
  numbers ("7 8").
- Each flow lists exactly the `nodes` and `edges` it lights up. Every box and arrow belongs to at least one
  flow, or is context (frames, notes).
- Steps are plain strings, or `{text, from, to, edge}`: then the stepper lights that hop (the arrow marches).
  Prefer the object form so the reader can walk the flow.
- `decisions: ["R1"]` on a box or flow links it to decision cards (both ways). An open card puts an amber
  dot on the box.
- Text fits: titles about 20 characters per 195 px (the icon takes room), sub-lines about 28.

### Words
- Plain English, short sentences, one idea each. Name parts by what they do.
- Every term the reader may not know goes in the glossary. Use the user's own words for things.
- Box texts: *What it is* / *Why it exists* / *Talks to* — one or two sentences each.
- Flow steps start with the acting part in bold: `<b>Worker</b> rebuilds the report.`
- Numbers and names, not vague words. Facts carry a source; guesses are marked open.

---

## 3. Output Specification

- One `.html` file, everything inline: no external scripts, fonts or images. Size target under 300 KB.
- Copy `template.html` (same folder as this skill) and replace only the **CONTENT** block at the top of
  the script (`PAGE`, `GLOSSARY`, `D1`…`DIAGRAMS`, `CARDS`, `DOCS`, `TABS`). Keep the CSS and the **ENGINE** block as
  they are. Add CSS only for a new component, using the same tokens (`--acc`, `--ok`, `--warn`, `--bad`,
  `--inf`, `--mut`, `--cd`, `--bd`).
- `PAGE.key` is unique per page (it scopes the saved review marks).
- Footer (`PAGE.source`): date, ticket, docs and queries behind the page. No customer user names.
- Save where the user's docs for that work live (for example `docs-local/<topic>/<name>.html`), never in a
  product repo unless asked.

---

## 4. Execution Instructions

1. Collect the facts in §1. List any gap as an open item; do not fill it with a guess.
2. Sketch the grid in words first: rows (bands), which boxes go in each, and which flows exist.
3. Copy `template.html` to the target path. Fill `PAGE`, `GLOSSARY`, the diagram(s), the flows, then `CARDS`
   and `TABS`. For a doc review, fill `DOCS` with the findings from §2 "Reviewing design docs"; otherwise
   set `DOCS = []` and drop the Docs tab. Remove the sample content completely.
4. Check the script parses: extract the last `<script>` and run `node --check` on it.
5. Run the page's self-check. On load it runs `window.__validate()` and writes the result on
   `<body data-validate>`:
   `chrome-headless-shell --headless --virtual-time-budget=3000 --dump-dom file://<path> | grep -o 'data-validate="[^"]*"'`
   It must say `PASS`. A `FAIL: [...]` lists each problem in words: badge with no flow, unknown box or
   arrow in a flow or step, a step's arrow not in its flow, unknown decision, a box or arrow in no flow,
   a box without what / why / talks, text overflowing a box, overlapping boxes, an arrow through a box,
   a label over a box or outside the picture, a bad anchor; for docs: unknown type, status, checklist item
   or link, a finding whose section is not in the doc, findings without `sections`, repeated ids. Fix and run again.
6. Look at it: `chrome-headless-shell --headless --virtual-time-budget=3000 --window-size=1440,1100
   --screenshot=out.png file://<path>`, also at 1024 and 390 wide, each tab (`?tab=<id>`) and one step
   (`?tab=a&dg=<id>&flow=2&step=1`). For dark, `--force-dark-mode` does not reach the page: test a copy with
   `localStorage.setItem("explainer-theme","dark")` in a head script. Playwright's copy of the shell lives in
   `~/Library/Caches/ms-playwright/chromium_headless_shell-*/`. Read each screenshot and fix what looks
   wrong (crowding, empty areas) that the self-check cannot see.
7. Show the user the screenshot and the path. Publish or share only when asked.

---

## 5. Constraints & Directives

- Never copy another page's content into a new page; reuse the layout only.
- Never draw an arrow through a box or over a label; never leave a box text overflowing. Never show a page
  whose self-check says FAIL.
- Never present an unverified fact as settled: mark it open, or put it in the flow's "Open" row.
- Keep `localStorage` use inside the template's `store` wrapper (it can fail in private windows).
- No `alert`, `confirm` or `prompt`: give feedback on the button itself, as the template does.
- Keep both themes working: use the CSS tokens, never fixed colours in new CSS.
- Plain English throughout (see the user's plain-English rule); no unexplained jargon.

### How to Trigger:
> "make an architecture page", "draw the architecture with explanations", "explain this design visually",
> "a page like the settings review page", "diagram this flow", "review these HLD / LLD / ADR docs"
