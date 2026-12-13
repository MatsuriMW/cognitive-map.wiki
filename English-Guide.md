# Cognitive Map — Complete English Guide

> **Vision**: **Cognitive Map** (Obsidian plugin display name **Cognitive Map**, preserving internal plugin directory ID `card-walk` for seamless backward compatibility) unites two complementary ideas:
> 1. **The Cognitive Delta Loop** — turning the raw information *delta* from human–AI work into durable, human-owned *alpha*.
> 2. **An Architectural Cognitive Map** — embodying cognitive science (FSRS-6 memory dynamics, Method of Loci spatial constancy, Kevin Lynch's urban legibility, Edward Tufte's truthful elevation datum, and Socratic depth) as a living 2.5D city sandbox in Obsidian.

![Live Cognitive Map Overview](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-overview.png)

---

## Part 1: The Cognitive Delta Loop (*Delta* → *Alpha*)

### Why AI Needs a Human Cognitive Loop
AI drops the friction of *getting an answer* close to zero. When internalization also has zero friction, understanding collapses into a **fluency illusion**: clear in the chat window, forgotten or untransferable two days later.

Cognitive Map re-architects both ends asymmetrically:
- **Ultra-low friction at capture**: `/btw` side-questions, handwritten journal confusion, `thought X -> actually Y` belief reversals, engineering taste redlines, and quick editor selections flow effortlessly into a staging **Card Inbox** (`Inbox/`).
- **Deliberate desirable difficulty at internalization**:
  - **SRS (Time friction)** via built-in **FSRS-6** fights passive forgetting.
  - **Socratic Tutor (Thinking friction)** fights shallow memorization by probing mechanisms, boundaries, unseen transfer cases (`>= 14d` mature cards), and wild lapses without spoiling cloze answers.

### Two-Layer Orthogonal Taxonomy
1. **Upstream 4-Bucket Routing**:
   - **One-off project noise** → dropped from the learning stream.
   - **Project-local terminology** → kept in project glossaries.
   - **Atomic durable knowledge** (cross-project concepts, belief reversals, taste rules) → `Card Inbox/YYYY-MM-DD.md` for human approval.
   - **Structural mental models & high-risk assumptions** → `Card Inbox/Tutor Queue.md` (enters SRS only if live probing exposes a concrete gap).
2. **Downstream `#ct/*` Card Types** (placed before `#card`): `#ct/term` (`0.5`), `#ct/contrast` (`1.2`), `#ct/correction` (`1.8`), `#ct/check` (`1.5`), `#ct/tutor`.

### 4-Source Harvesting, Human Gate & Alpha Utility Loop
- **4-source scan**: Desktop Agent Deck live questions + always-merged cross-device `_btw-feed.md` + Dream memory multi-line answers (`refuted` P0 / `lesson` / `pattern`) + `done/*.md` explicit markers (`Pin:`, `📌`, `❓`, etc.) + journal list items + **Paste AI chat** (local rule extraction or BYOK deep mining 1–3 high-Alpha drafts).
- **Quiet triage & protection**: Lightweight zero-write daily pulse (`✦N`), unified keyboard triage across harvest + Inbox (`j/k`, `Space/Enter`, `P`, `X`, `D`, `T`, `E`, multi-step `Z` undo), 7-day rolling promote budget, 14-day stale folding, and multi-card consolidation into 1 principle card.
- **Wild Lapses & Real-World Alpha (`★`) Feedback**:
  - If a newly asked question matches an existing card, Cognitive Map flags **Re-asked card** with 1-click **Revisit in Tutor** and **Review sooner**.
  - Pressing `S` or clicking **`★` (Helped in real work)** logs to `Card Inbox/_helped.md` (`private: true`), boosts future harvest candidates in those proven domains (`+12..+18` `★ High-Alpha`), and lights up **Alpha CBD courtyards & roof beacons** on the 2.5D map.
  - Retiring stale knowledge (`_retired.md` `[obsolete]`) removes obsolete keys cleanly and gently deprioritizes low-yield noise while preserving note prose.

---

## Part 2: Cognitive Map — Using Architecture to Represent Cognitive Science

Instead of force-directed hairballs that reshuffle every time you add a note, Cognitive Map maps **orthogonal cognitive variables** onto clean, readable **architectural geometry**.

![Architectural Cognitive Space Comparison](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-architecture-en.svg)

### 1. Single-Pillar FSRS-6 DSR Geometry

Ground coordinates $(X, Y)$ encode pure **semantic topology** (`[[wikilink]]` + non-date path clustering across Districts → Concept Courtyards → Alleys, honoring strict **1 card = 1 lot conservation**). Every vertical architectural attribute encodes **FSRS-6 DSR** directly:

![2.5D Memory Pillar Anatomy & FSRS-6 DSR Geometric Mapping](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-dsr-anatomy-en.svg)

| Architectural Dimension | Bound Variable | Cognitive Meaning & Exact Mapping |
| :--- | :--- | :--- |
| **Total Crown Height $Z(S)$** | **Stability $S$** | Days retained at $R=90\%$ (multi-cloze aggregates by **median $S$**, calibrated 1:1 to `0d–180d` ruler). Dormant: `3.4 px`; active: $\min\!\left(74,\; 6 + 66\cdot\frac{\log_2(1+S)}{\log_2(366)}\right)$ |
| **Solid Core vs. Ghost Top** | **Retrievability $R(\Delta t, S)$** | Recall probability **today** (alerts on **weakest subcard $R$**). When `due <= now` and $R < 90\%$, upper floors weather into dashed scaffolding ($R \in [70\%, 90\%)$ glows cyan as the golden restoration window) |
| **Seismic X-Brace + Stepped Base** | **Difficulty $D \ge 7.1$** or `lapses >= 1` | Mounts a `2.4 px` 3D stepped footing and carbon-black X-bracing across visible facades |
| **Glass Curtain-Wall vs. Concrete** | **Consolidation Stage** (`shortTerm`) | Inspired by FSRS-7 short/long-term distinction (FSRS-6 compatible): translucent glacier glass + ribs while $S < 7\text{d}$ or `reps <= 2`; cures into solid Prussian cobalt steel-concrete afterward; `burned` earns a silver monument crown |
| **Underground `-Z` Pilings & Silhouettes** | **Socratic Tutor Depth** + `#ct/*` | Tapered `-Z` piling $5 + 11\log_2(1+n)$ (capped at `46 px`) separates deep inquiry from recall height; `#ct/contrast` renders as twin towers, `#ct/correction` as a mid-height stepped fault |

### 2. Log-Compressed Elevation Tiers & Four-State Dynamics

Logarithmic $\log_2(1 + S)$ compression prevents one-review skyscrapers while stratifying pillars cleanly from dormant `3.4 px` stakes to `64–74 px` Evergreen landmarks:

![Log-Compressed Pillar Elevation Tiers & Cool-Monochrome Maturity Scale](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-pillar-tiers-en.svg)

FSRS-6 equations couple $D$, $S$, and $R$ dynamically into visible physical behavior — paired with a **spoiler-safe `1/2/3/4` post-rating elevation rail** (hidden until reveal):

![FSRS-6 DSR Pillar Lifecycle & 1/2/3/4 Post-Rating Elevation Prediction Gauge](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-pillar-dynamics-en.svg)

1. **Time elapses without review ($\Delta t \uparrow \rightarrow R \downarrow$, $S$ fixed)**: Crown height stays fixed while the solid core recedes downward, exposing weathered dashed scaffolding — young low-$S$ towers erode quickly while $S = 180\text{d}$ landmarks barely weather.
2. **Edge-of-forgetting restoration surge**: Because `nextRecallStability` scales with $\exp(w_{10}\cdot(1 - R)) - 1$, reviewing at $R \approx 100\%$ adds minimal height, whereas rescuing a **weathered tower** ($R \approx 75\%\text{–}85\%$) re-pours the top solid *and* jumps higher.
3. **Difficulty damping & lapse bracing**: High $D$ damps per-review gain via $(11 - D)$; rating **`1 Again`** drops stability $-\Delta Z$ and mounts seismic X-bracing.

### 3. Live Sidebar Sync, Vitality Lights-Out, X-Ray & Spatial Repair

| Follow Close-Up & Predictions | Lights-Out Vitality & `?` Guide | In-Place Audit & Repair |
| :---: | :---: | :---: |
| ![Follow Close-Up](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-follow-review.png) | ![Vitality & Guide](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-vitality-guide.png) | ![In-Place Inspector](https://raw.githubusercontent.com/MatsuriMW/cognitive-map/main/docs/cognitive-map-inspector.png) |

- **Single Review Console**: Your sidebar stays the sole review console (`CardView`); every reveal, hover rating hint, answer, `★` hit, burn, and Socratic Tutor turn animates the map in real time — and any district or card can launch straight back into sidebar review.
- **9-Category Structural Audit**: Detects `overgrown_or_dupid` (long cards or duplicate `^block-id`s with 1-click reassignment), `anki_legacy` (1-click local FSRS import), `unanchored_knowledge` (assign wikilink to a subject with undo), `empty_shell` / `fleeting_pseudo` (1-click drop `#card`), `elliptical_stem` (queue for Tutor), and `inbox_draft` (cyan scaffolds with in-place Promote / Dismiss).

---

## Part 3: Design Philosophy Lineage

1. **Kevin Lynch (*The Image of the City*)**: Districts (configured subjects), Edges (3.4 px courtyard alleys + north empty priority plots), Paths (live `revlog` walk trails), Nodes (hover-only parabolic `[[wikilink]]` skybridges), and decoupled Centroid Labels (`◇`) vs. Landmark Spires (`◆`).
2. **Edward Tufte**: Pure-$S$ truthful elevation datum (`0d–180d`), strict `1:1` lot conservation, zero chartjunk, and calm cool-monochrome contrast (`blue` / `cyan` / `graphite`).
3. **Method of Loci**: Districts sort deterministically by configured `subjects` order (`districtSort`), anchoring every domain to a stable compass quadrant so the city matures into a personal **spatial memory palace**.
4. **Desirable Difficulty & Anti-Anxiety Discipline**: Dual friction (SRS + Socratic Tutor), strict anti-spoiler guards before reveal, honest non-punitive flow, Rest Passes, weekly Inbox budgets, and real-world `★` Alpha utility feedback.
5. **Local-First Engineering**: Zero telemetry, offline FSRS-6 default, optional AnkiConnect/Upstash/BYOK Tutor, Markdown-first open contracts, acyclic 4-layer DAG, `<= 450`-line modules.
