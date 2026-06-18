# PRD: QuickSeq — Lightweight Sequence Diagram Generator

**Version:** 0.3 Draft  
**Author:** Deepak  

---

## 1. Problem Statement

Teams working on automotive and IT delivery projects routinely need sequence diagrams
for specifications, design reviews, and stakeholder communication. In practice, four
compounding problems make this harder than it should be.

**Problem A — The tooling landscape is inaccessible in enterprise environments.**
Commercial diagramming tools such as Visio and draw.io require licenses that are not
universally available across service-company teams — onsite members are often excluded
from site-wide license allocations. Free alternatives from public freeware sites are
frequently blocked by corporate security policy. Installing any tool requires local
administrator privileges that most project team members do not hold. The result: team
members resort to Excel, the one tool universally available, to draw diagrams it was
never designed for.

**Problem B — Manual diagramming is slow, inconsistent, and hard to maintain.**
Drawing sequence diagrams in Excel is tedious, produces inconsistent output, and is
difficult to update when flows change. Every revision is essentially a redraw. Output
quality varies by individual skill, and diagrams rarely look professional enough for
client-facing documentation without significant additional effort.

**Problem C — Diagrams drawn from memory drift from reality.**
Sequence diagrams are typically created by technical leads or architects from
recollection or design documents — not from observed execution. Over time, and
especially during debugging and root-cause analysis, these diagrams diverge from what
the system actually does. Bugs hide in the gap between the assumed flow and the real
one. Regenerating an accurate diagram from an actual execution trace currently requires
heavyweight instrumentation frameworks, server-side tooling, or significant manual
effort.

**Problem D — No zero-install, zero-license option exists for this niche.**
The tools that could solve the above — Mermaid, PlantUML, draw.io — each require
developer toolchain setup, a network-accessible server, installation privileges, or a
paid license. There is no single-file, self-contained tool a team member can receive
over email or chat, open in a browser, and use immediately without IT involvement.

**QuickSeq** addresses all four. It is a single HTML file — no installation, no license,
no server, no admin privileges required. It functions as a fast manual diagram editor
for documentation, and as a log-driven automatic diagram generator for teams that
instrument their code at module boundaries. A diagram that previously took thirty
minutes in Excel takes under three minutes in QuickSeq.


---

## 2. Goals

- Produce a correct, readable sequence diagram from plain text input in under 2 minutes
- Zero installation — opens in any modern desktop browser as a single HTML file
- Export to SVG and PNG for use in Excel, PowerPoint, Word, and spec documents
- Require no training — syntax readable by a non-technical stakeholder
- Support log-driven automatic diagram generation by ingesting a structured execution log file
- Work without a license — freely usable by onsite and offshore team members equally

---

## 3. Non-Goals (Explicit Scope Limits)

- No drag-and-drop visual editor
- No UML loop/alt/opt fragment boxes (grouped condition blocks spanning multiple steps)
- No parallel execution blocks
- No activation boxes or lifeline destruction markers
- No colour theming or custom styling in v1
- No cloud sync, no backend, no multi-user collaboration
- No mobile or responsive layout
- No version history or autosave

---

## 4. Use Cases

### Use Case 1 — Manual Diagram Authoring
A delivery manager, business analyst, or solution architect types or pastes a sequence into the editor, sees it render live, and exports a PNG or SVG for a spec document or stakeholder presentation. This replaces Excel-based diagramming. Target: under 3 minutes for a 10-step flow.

### Use Case 2 — Log-Driven Automatic Diagram Generation
A developer instruments module interface boundaries in their code with a lightweight logging convention (see Section 5.8). They run the code once in a test or debug scenario. The resulting log file — a clean `.seq` file written separately from the main system log — is loaded into QuickSeq. The sequence diagram renders automatically from the actual execution trace, with no manual typing. This produces documentation that reflects what the code actually does, not what was assumed during design.

### Use Case 3 — Diagram Version Control
A team saves diagrams as `.seq` files alongside their code or specification documents. When the flow changes, they edit the `.seq` file and reload. The `.seq` file becomes the source of truth — human-readable, diffable in any text editor or git, and renderable on demand without any tool license.

---

## 5. Input Syntax Specification

The tool accepts plain text in a textarea. Syntax is case-insensitive. Lines are processed top to bottom.

### 5.1 Actor Declaration (Required, Line 1)

```
ACTORS: A, B, C, D
```

- Declares participants left to right, in the order listed
- Maximum 8 actors
- Actor names are short labels (recommended: 2–10 characters)
- Duplicate names are ignored; last declaration wins position

### 5.2 Message Arrow

```
A TO B: MESSAGE_LABEL
```

- Draws a horizontal arrow from A to B with label
- Label is everything after the colon, rendered as-is
- Auto-numbered sequentially (1, 2, 3...) in order of appearance
- Unknown actor names not in ACTORS line are silently added to the right

### 5.3 Self-Call

```
A TO A: INTERNAL CHECK
A TO A: RETRY (max 5 attempts)
A TO A: WAIT (30s timeout)
```

- Renders as a small rectangular looping arrow on the right side of actor A's lifeline — exits right, loops back to the same lifeline
- Labelled and numbered like any other message
- Label can carry timing, retry, or condition text — rendered as-is

### 5.4 Return Arrow

Return arrows are not auto-generated. User types them explicitly:

```
B TO A: ACK
```

### 5.5 Notes / Comments (Optional)

```
NOTE: Ignition state assumed ON at this point
```

- Renders as a full-width annotation box spanning all lanes
- Appears in sequence at the position it is typed
- Does not receive a sequence number

### 5.6 Blank Lines and Comment Lines

- Blank lines are ignored
- Lines starting with `//` or `#` are ignored (inline documentation)

### 5.7 Full Example

```
ACTORS: HMI, AUDIO_MGR, RADIO, BT
HMI TO AUDIO_MGR: PLAY_REQUEST (source=RADIO)
AUDIO_MGR TO RADIO: ACTIVATE
RADIO TO AUDIO_MGR: ACTIVE_ACK
NOTE: Bluetooth conflict check begins here
AUDIO_MGR TO BT: STATUS_QUERY
BT TO AUDIO_MGR: STATUS_RESPONSE (state=IDLE)
AUDIO_MGR TO HMI: PLAY_GRANTED
HMI TO HMI: UPDATE_UI
```

### 5.8 Log Instrumentation Convention (For Automatic Generation)

To enable Use Case 2, developers add a single log statement at each **module interface boundary** — not inside modules, not at sub-function level. The convention is:

```
[SEQ] A TO B: MESSAGE_LABEL
[SEQ] B TO B: RETRY (attempt=1)
[SEQ] B TO A: ACK
```

**Rules for instrumentation:**

- The `[SEQ]` prefix tag is mandatory — the parser strips all other log content and processes only tagged lines
- Log only at the point where one module calls another, or makes a significant internal state transition
- Do NOT log at sub-function or internal implementation level — actor count explosion breaks the diagram
- Write `[SEQ]` lines to a **dedicated separate log file** (e.g. `sequence.log`) — not mixed into the main system log. This eliminates the need for noise-stripping parsers entirely
- The `ACTORS:` line must be manually prepended to the log file or added as the first `[SEQ]` entry at process startup

**Example instrumentation (pseudocode):**

```
// At module boundary in AUDIO_MGR when receiving from HMI:
seqlog.write("[SEQ] HMI TO AUDIO_MGR: PLAY_REQUEST (source=RADIO)")

// At module boundary when AUDIO_MGR calls RADIO:
seqlog.write("[SEQ] AUDIO_MGR TO RADIO: ACTIVATE")
```

**Why module-interface level only:**

Instrumenting at sub-module or function level causes actor count to explode beyond the 8-actor limit and produces unreadable diagrams. The constraint is a design principle: one actor = one named module with a defined external interface. Internal implementation details belong in the main log, not in `sequence.log`.



### 6.1 Layout

- Actor boxes rendered as rectangles at top, evenly spaced
- Vertical lifelines extend downward from each actor box
- Arrows are horizontal, labelled above the arrowhead
- Sequence numbers appear as prefixes on the label: `1. PLAY_REQUEST`
- Minimum lane width: sufficient to fit the longest label without truncation
- Canvas height: computed from number of messages × row height

### 6.2 Arrow Directions

- Left-to-right: standard filled arrowhead on right
- Right-to-left: standard filled arrowhead on left
- Self-call: small rectangular loop to the right of the lifeline, returns to same lifeline

### 6.3 Notes

- Full-width shaded rectangle spanning all lanes
- Italic text, no sequence number

### 6.4 Canvas Behaviour

- SVG rendered inline in the browser
- No pan or zoom in v1 (out of scope)
- Canvas auto-sizes to content

---

## 7. Export Specification

### 7.1 SVG Export

- Button: **Download SVG**
- Exports the rendered SVG as a `.svg` file
- Scales cleanly at any zoom in PowerPoint, Word, Confluence
- Recommended for documentation use

### 7.2 PNG Export

- Button: **Download PNG**
- Exports at 2x resolution for sharpness on high-DPI screens
- Uses browser canvas API to rasterise the SVG
- Recommended for quick paste into Excel or chat tools

### 7.3 Save as .seq File

- Button: **Save .seq**
- Saves the current textarea content as a plain text `.seq` file
- Implementation: ~5 lines — Blob + anchor download attribute
- User keeps the `.seq` file as the source of truth for their diagram

### 7.4 Load .seq or Log File

- Button: **Load .seq**
- Opens a file picker — accepts `.seq` files (manually authored) and `sequence.log` files (generated by instrumented code)
- Parser strips `[SEQ]` prefix tags automatically if present, so log files load without preprocessing
- Reads file as plain text, populates the textarea, preview re-renders immediately
- Overwrites current textarea content (no merge) — user should save current work before loading
- This is the entry point for **Use Case 2** (log-driven generation) and **Use Case 3** (version-controlled diagrams)


```
┌────────────────────────────────────────────────────────────┐
│  QuickSeq — Sequence Diagram Generator                     │
├──────────────────────┬─────────────────────────────────────┤
│                      │                                     │
│  TEXT INPUT          │   LIVE PREVIEW (SVG)                │
│  (textarea)          │                                     │
│                      │                                     │
│                      │                                     │
│                      │                                     │
├──────────────────────┴─────────────────────────────────────┤
│  [Download SVG]  [Download PNG]  [Save .seq]  [Load .seq]  [Clear] │
└────────────────────────────────────────────────────────────┘
```

- Two-column layout: editor left, preview right
- Preview updates on every keystroke (debounced ~300ms)
- Error line displayed below editor if syntax is unparseable
- No modal dialogs, no settings panel

### 8.1 Keyboard Flow

- User types a line in the textarea
- Tab moves focus to a commit button
- Enter commits the line — parser runs, preview updates, focus returns to textarea
- This prevents accidental mid-line parses and gives a natural "done with this step" rhythm
- Ctrl+Z in the textarea provides native undo

---

## 9. Technical Approach

- Single `.html` file — no dependencies, no install, no server
- Pure HTML + CSS + Vanilla JavaScript
- SVG rendered programmatically via DOM API
- PNG export via `<canvas>` element and `toDataURL()`
- Estimated file size: under 30KB
- Tested browsers: Chrome, Edge, Firefox (desktop only)

---

## 10. Limitations (Known and Accepted)

| Limitation | Impact | Decision |
|---|---|---|
| Max 8 actors | Sufficient for most flows; beyond 8 the diagram becomes unreadable anyway | Accepted |
| No UML fragment boxes (loop/alt/opt) | Cannot visually group conditional or repeating blocks | Accepted; use NOTE lines for annotation, finish in PPT/Word |
| No nested decision branches | Cannot show conditional flows inline | Accepted for v1 |
| No activation boxes | Slightly less formal than UML standard | Accepted; adds clutter |
| No zoom/pan | Very long diagrams may not fit screen | Accepted; export to SVG and zoom in PPT |
| Long labels may overflow lane width | Lane width is fixed per actor | User responsibility to use short labels |
| PNG quality depends on browser canvas | Some browsers render slightly differently | SVG recommended for precision use |
| Load overwrites current content | No merge or diff | Accepted; user saves before loading |

---

## 11. Out of Scope for v1 — Possible v2 Additions

- Named diagram title rendered at top of export
- Dashed return arrow style distinct from solid request arrows
- Colour coding per actor
- Dark mode
- Keyboard shortcut to export
- Merge/diff when loading a .seq file over existing content

---

## 12. Success Criteria

**Use Case 1 — Manual authoring:** A team member opens the HTML file in Chrome, types a 10-step sequence, and exports a PNG or SVG that drops directly into a spec document without further editing. Time: under 3 minutes.

**Use Case 2 — Log-driven generation:** A developer adds `[SEQ]` log statements at module boundaries, runs the code, loads `sequence.log` into QuickSeq, and sees a correct sequence diagram with zero manual typing. Time from load to diagram: under 30 seconds.

**Use Case 3 — Version control:** A `.seq` file saved today loads and renders correctly in QuickSeq six months later with no tool upgrade, no license renewal, and no compatibility issue.

