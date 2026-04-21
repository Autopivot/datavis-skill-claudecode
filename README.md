# 📊 DataVis Skill for Claude Code

A battle-tested **Data Visualization skill** for [Claude Code](https://claude.ai/claude-code), synthesized from a full university-level Data Visualization course (ARTS1422, ShanghaiTech University — ViSeer Lab). When activated, this skill instructs Claude to follow rigorous academic visualization principles whenever it builds a vis system for your research or academic projects.

---

## What It Does

When you invoke this skill, Claude Code will:

- **Choose the right chart** for your data type automatically (temporal, hierarchical, network, geographic, high-dimensional, text, etc.)
- **Enforce design principles**: Data-Ink Ratio, Graphical Integrity, no Chart Junk, Small Multiples
- **Follow the 5-step user-centric design workflow** before writing any code
- **Design proper interactions**: Shneiderman's Mantra (Overview → Zoom & Filter → Details on Demand), Brushing & Linking, Focus + Context
- **Apply correct color rules**: sequential/diverging/categorical palettes, colorblind-safe defaults
- **Architect multi-view visual analytics systems** with coordinated, linked views
- **Avoid anti-patterns**: no 3D pie charts, no truncated axes, no rainbow colormaps, no hairball graphs

### Coverage

| Topic | Lectures |
|-------|----------|
| Intro, Why Vis, Pipeline, Subfields | L1 |
| User-Centric Design Lifecycle | L2 |
| Perception & Cognition, Gestalt | L3 |
| EDA, Graphics Design, Visual Encoding, Statistical Charts | L4–5 |
| Geographic & Urban Visualization | L6 |
| High-Dimensional DataVis (PCA, t-SNE, Parallel Coords) | L7 |
| Text & Cross-Media Visualization | L8 |
| Hierarchical DataVis (Treemap, Sunburst, Node-Link) | L9 |
| Network & Social Media Visualization | L10 |
| Temporal Data Visualization (Streamgraph, DTW, SAX) | L11 |
| Interaction Design Patterns | L12 |
| Visualization for Explainable AI (VIS4XAI) | L13 |
| AI for Visualization (AI4VIS) | L15 |
| Visualization for LLMs (VIS4AI) | L16 |

---

## Installation

### Step 1 — Download `SKILL.md`

Clone this repo or download `SKILL.md` directly:

```bash
git clone https://github.com/buzhy2003/datavis-skill-claudecode.git
```

Or download the raw file:

```bash
curl -O https://raw.githubusercontent.com/buzhy2003/datavis-skill-claudecode/main/SKILL.md
```

### Step 2 — Place it in Your Claude Code Skills Directory

Claude Code reads skills from a `skills/` folder inside your project's `.claude/` directory, or from your global Claude Code config.

**Option A — Project-level (recommended for academic projects):**

```bash
mkdir -p your-project/.claude/skills/datavis
cp SKILL.md your-project/.claude/skills/datavis/SKILL.md
```

**Option B — Global (applies to all Claude Code sessions):**

```bash
mkdir -p ~/.claude/skills/datavis
cp SKILL.md ~/.claude/skills/datavis/SKILL.md
```

### Step 3 — Activate in Claude Code

Once the file is in place, invoke the skill in any Claude Code session using the slash command:

```
/datavis
```

Or ask Claude explicitly at the start of your session:

```
Please read and follow the DataVis skill from .claude/skills/datavis/SKILL.md for this project.
```

---

## Usage Examples

Once activated, you can give natural-language commands:

```
Build a temporal visualization for my stock price CSV. Multiple tickers, show trends and anomalies.
```

```
I have a citation network with 500 nodes. Design a visual analytics system with node-link + adjacency matrix views.
```

```
Create a geographic visualization of taxi trajectory data in Shanghai. Show OD flows and congestion heatmap.
```

```
Visualize this high-dimensional feature matrix (32 attributes, 10k rows) for my ML paper.
```

Claude will follow the skill's design workflow, choose appropriate chart types, apply Tufte's principles, and generate interaction-capable code.

---

## Skill Structure (`SKILL.md`)

```
Part 1 — Core Philosophy
Part 2 — The Design Workflow (5 Steps)
Part 3 — Five Non-Negotiable Design Principles
Part 4 — Chart Selection by Data Type
    4.1 Tabular / Statistical
    4.2 Temporal
    4.3 High-Dimensional
    4.4 Hierarchical
    4.5 Network / Graph
    4.6 Geographical / Spatial
    4.7 Text / Document
Part 5 — Interaction Design Taxonomy
Part 6 — Multi-View System Architecture
Part 7 — Color Usage Rules
Part 8 — XAI Visualization (VIS4XAI)
Part 9 — Implementation Checklist
Part 10 — Anti-Patterns & Quick Chart Picker
```

---

## Theoretical Foundation

This skill encodes principles from:

- **Edward Tufte** — Data-Ink Ratio, Chartjunk, Small Multiples (*The Visual Display of Quantitative Information*)
- **Ben Shneiderman** — Visual Information Seeking Mantra, interaction taxonomy
- **Tamara Munzner** — Nested model of visualization design (*Visualization Analysis and Design*)
- **IEEE VIS** research tradition — SciVis, InfoVis, VAST
- **ViSeer Lab** (ShanghaiTech) — Prof. Quan Li's ARTS1422 course materials

---

## Requirements

- [Claude Code](https://claude.ai/claude-code) (any recent version)
- No additional dependencies — this is a pure prompt skill (`.md` file)

---

## Contributing

Pull requests welcome. If you have course notes from other DataVis curricula (e.g., CS448B Stanford, or other IEEE VIS-based courses), open a PR to extend the skill.

---

## License

MIT License — free to use, modify, and share.

---

*Made by [Zhuoyang Bu](https://github.com/buzhy2003) · ShanghaiTech University · ViSeer Lab*
