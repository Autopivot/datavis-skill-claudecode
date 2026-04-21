# DataVis Skill — Academic Visualization Systems
> Source: ARTS1422 Data Visualization course notes (ShanghaiTech University, ViSeer Lab)
> Purpose: Authoritative guidelines for Claude Code when building data visualization systems for academic projects.

---

## When to Apply This Skill

Apply this skill whenever you are asked to:
- Build a data visualization system, dashboard, or visual analytics tool for research or academic purposes
- Recommend or implement a chart type for a given dataset
- Design interactive multi-view visualization interfaces
- Evaluate or critique a visualization design
- Explain how to encode data visually

---

## Part 1 — Core Philosophy

Data visualization has one purpose: **produce insight**, not decoration. Every pixel must earn its place.

The three functions of visualization, in order of priority:
1. **Analyze data** — surface hidden patterns, support hypothesis
2. **Represent information** — faithfully encode data into visual form
3. **Communicate data** — convey findings to an audience

Always keep the human in the loop. Visualization is most valuable when a fully automated solution does not exist or cannot be trusted — it hands the steering wheel to the human analyst.

---

## Part 2 — The Design Workflow (User-Centric, 5 Steps)

Before writing any code, work through these steps:

### Step 1 — Understand the User and Task
- Who will use this? (Domain expert? Novice? Developer?)
- What analytical tasks must they perform? (Find outliers? Compare trends? Explore clusters? Detect events?)
- What is the data about? What are the key entities, attributes, and relationships?

**Low-level analytical tasks to identify:**
`retrieve value | filter | sort | cluster | correlate | compute derived value | find extremum | determine range | characterize distribution | find anomalies`

### Step 2 — Characterize the Data
Identify your data type before choosing any chart. This is non-negotiable.

| Data Type | Description | Examples |
|---|---|---|
| **Table** | Rows × attributes | CSV, spreadsheet |
| **Network / Graph** | Nodes + edges, directed/weighted | Citation graph, social network |
| **Tree / Hierarchy** | Nested parent-child | File system, taxonomy |
| **Temporal / Sequential** | Values indexed by time | Stock prices, sensor logs, DNA sequences |
| **High-Dimensional** | Many attributes per record | Feature vectors, genomics |
| **Geographical / Spatial** | Location-aware data | GPS trajectories, regional statistics |
| **Text / Document** | Natural language corpora | Papers, social media posts |
| **Field / Continuous** | Values at every point in space | Simulation, medical scan |

Identify attribute types for each dimension:
- **Categorical** (nominal) — no order
- **Ordinal** — ordered but not numeric (rank, grade)
- **Quantitative** — numeric, measurable magnitude
- **Cyclic** — wraps around (hour of day, compass bearing)
- **Diverging** — bidirectional around a neutral midpoint

### Step 3 — Choose Visual Encoding
Map data to visual channels following the effectiveness ranking (most → least expressive):

```
Position (x/y) > Length > Angle > Slope > Area > Volume > Color Saturation > Color Hue > Shape > Texture
```

**Rules:**
- Use **position** for the most important quantitative variable.
- Use **color hue** only for categorical variables (≤ 8 categories max).
- Use **color luminance/saturation** for ordered or quantitative variables.
- Avoid pure blue for text, lines, or small shapes.
- Never use 3D volume to represent 2D quantities — it creates perceptual distortion.
- Marks: **points** (0D), **lines** (1D), **areas** (2D), **volumes** (3D).

### Step 4 — Design Interactions
Every visualization system must have interaction. Static charts are not systems. See Part 5 for the full interaction taxonomy.

### Step 5 — Evaluate
- Does the visualization support the analytical tasks identified in Step 1?
- Is the data-ink ratio maximized?
- Would a user reading the chart reach the correct conclusion?

---

## Part 3 — Five Non-Negotiable Design Principles

Apply all five. These come directly from Tufte and the course fundamentals (L4-5).

### 1. Graphical Integrity
- Use consistent, proportional scales. Never truncate a bar chart axis at a non-zero value unless explicitly annotated.
- Show data variation, not design variation.
- Never use perspective/3D effects to represent 2D quantities.

### 2. Maximize Data-Ink Ratio
```
Data-Ink Ratio = Data ink / Total ink used in the graphic
```
- Remove all non-data ink that does not inform: unnecessary grid lines, redundant axis labels, decorative borders, background fills.
- Erase redundant data ink: if a bar chart has both bar height and a number label, one is redundant — keep the one that's more precise.

### 3. Eliminate Chart Junk
- **Vibration**: excessive cross-hatching or patterns create moiré effects — use solid fills.
- **Illusion**: 3D pie charts, perspective bar charts — never use them in academic contexts.
- **Visual Distortion**: graphic elements scaled by area when the data implies linear scaling (e.g., dollar signs scaled to height, not area).

### 4. Maximize Data Density
Pack as much information as possible into the display area — but never at the cost of legibility.
- Use **small multiples** to show the same chart structure across conditions or time slices.
- Use **sparklines** (tiny, axis-free inline charts) for embedding trends in tables or text.

### 5. Small Multiples
Repeat the same small chart form across multiple panels, varying one dimension per panel. This is the most powerful way to show change across groups, time periods, or parameters without requiring animation or complex interaction.

---

## Part 4 — Chart Selection by Data Type

### 4.1 — Tabular / Statistical Data
| Task | Recommended Chart |
|---|---|
| Distribution of 1 variable | **Histogram**, Box Plot |
| Compare categories | **Bar chart** (horizontal for many categories), Dot plot |
| Part-of-whole | Stacked bar chart (normalized), Pie chart only for ≤ 5 slices |
| Two-variable relationship | **Scatter plot** (add regression line + residual) |
| Multiple variables over many rows | **Heatmap** |
| Summary statistics | **Box plot** (show median, IQR, whiskers, outliers) |
| Embedded in text/table | **Sparkline** |

**Implementation notes:**
- Line charts: optimize aspect ratio so slopes average ≈ 45°. This is the banking-to-45° rule.
- Scatter plots: add a LOESS/polynomial curve to reveal trend, and a residual plot below.
- Never default to 3D bar or pie charts. They distort perception.

### 4.2 — Temporal Data
| Task | Recommended Chart |
|---|---|
| Single time series trend | **Line chart** |
| Multiple series comparison | Line chart with color encoding (≤ 8) or **small multiples** |
| Proportional evolution over time | **Streamgraph / ThemeRiver** (stacked areas, centered baseline) |
| Cyclical / seasonal patterns | **Radial chart**, **Calendar heatmap** (GitHub-style) |
| Multi-scale time | **Spiral timeline** (outer loop = macro period, inner = fine-grain) |
| Events and durations | **Gantt-style timeline**, Interval chart |
| Comparative alignment (e.g., patient cohorts) | **Relative time axis** (align to event T=0) |

**Design principles for temporal vis (L11):**
- Prioritize position/length for temporal encoding. Time → x-axis is the default.
- Use **Overview → Zoom & Filter → Details on Demand** (Shneiderman's Mantra).
- Support brushing on the time axis to filter views.
- For streaming data: aggregate before rendering; never plot millions of raw points.
- Use **Dynamic Time Warping (DTW)** for similarity between misaligned sequences.
- Use **SAX (Symbolic Aggregate Approximation)** to compress and index long time series.

### 4.3 — High-Dimensional Data
Data with ≥ 4 attributes. Use dimensionality reduction as a preprocessing step.

| Technique | When to Use |
|---|---|
| **PCA** (linear) | Data is approximately linear, need interpretable components |
| **t-SNE** (non-linear) | Cluster structure is important; output is for display only, not distance |
| **MDS** | Pairwise distances are the input; preserve global structure |

**Visual representations:**
| Representation | Best For |
|---|---|
| **Scatter Plot Matrix (SPLOM)** | ≤ 8 attributes, spot pairwise correlations |
| **Parallel Coordinates** | Many attributes, identify multivariate patterns; use brushing to filter |
| **Star / Radar Glyph** | Per-entity profiles; avoid when >7 axes |
| **Heatmap (entity × attribute)** | Large tables, row clustering |
| **Dust & Magnet** | Interactive exploration with attribute-pull magnets |

**Parallel Coordinates tips:**
- Use transparency or density encoding when lines overlap heavily.
- Add axis reordering — adjacent axes show correlation best.
- Support brush-and-filter per axis.

### 4.4 — Hierarchical Data
| Representation | Best For |
|---|---|
| **Node-Link (Orthogonal / Dendrogram)** | Shallow hierarchies, tree structure communication |
| **Node-Link (Radial)** | Space-efficient, deeper trees; root at center |
| **Treemap** | Quantitative leaf values; each rectangle ∝ node value |
| **Sunburst** | Hierarchical proportion; rings = levels |
| **Icicle Diagram** | Unbalanced hierarchies where level-count comparisons matter |
| **Voronoi Treemap** | Organic aesthetic; influence-zone metaphor |

**Rules:**
- Node-link is best when path-following matters (call stacks, word trees).
- Space-filling (treemap, sunburst) is best when the quantitative value at each node is primary.
- Add distortion (fisheye) or filtering for deep hierarchies to avoid exponential node growth.
- Use recursive layout algorithms; avoid hardcoded positions.

### 4.5 — Network / Graph Data
| Representation | Best For |
|---|---|
| **Force-Directed Layout** | General graphs; reveals community structure |
| **Sugiyama (Layered)** | DAGs, flow graphs, call graphs, citation networks |
| **Arc Diagram** | Ordered sequences with long-range edges |
| **Circular / Ring Layout** | Community or social graphs with ring topology |
| **Adjacency Matrix** | Dense graphs (>100 nodes), pattern detection in structure |
| **NodeTrix** | Hybrid: matrix for dense communities, node-link for inter-community |

**Rules:**
- Force-directed: O(N²) naive; use Barnes-Hut approximation for N > 1000.
- Adjacency matrix: node ordering is critical — apply spectral ordering or hierarchical clustering to reveal block structure.
- **Edge bundling**: use for large graphs where edge density causes visual clutter. Bundle edges by similar trajectory (kernel density or frequency-domain methods).
- Encode centrality via node size; encode community membership via color.
- Always provide pan + zoom interaction.

**Network centrality encoding:**
- Degree → node size
- Betweenness → node border thickness or glow
- Community → node color hue

### 4.6 — Geographical / Spatial Data
| Data Shape | Representation |
|---|---|
| **Point** (lat, lon, optional weight) | Scatter map, density heatmap, cluster bubbles |
| **Line / Path / Trajectory** | Flow map (bundle paths), animated trajectory |
| **Region / Area** | Choropleth map, Cartogram, Dorling Cartogram |

**Choropleth map warnings:**
- It encodes color by geographic area, not population. Large rural regions dominate visually.
- Mitigation: use **Cartogram** (area distorted by variable) or **Dorling Cartogram** (circles proportional to variable, no geographic distortion).
- Use **sequential color scales** (single-hue luminance ramp) for continuous data.
- Use **diverging color scales** for data with a meaningful midpoint (e.g., deviation from average).
- Never use rainbow/spectral color maps for quantitative data.

**Urban / Smart City analytics (L6):**
- Combine OD (origin-destination) matrices with trajectory heatmaps.
- Use multi-view linking: map view + time axis + attribute filter.

### 4.7 — Text Data
| Task | Technique |
|---|---|
| Keyword frequency overview | **Word cloud (Wordle)** — size ∝ TF-IDF weight |
| Topic evolution over time | **ThemeRiver** — x = time, color = topic, width = frequency |
| Document similarity | **Scatter plot** of document embeddings (MDS or t-SNE) |
| Sentiment over time | **Emotional arc** (line), matrix-based opinion grid |
| Document structure / hierarchy | **FacetAtlas**, multi-level document vis |

**Text preprocessing steps (always required):**
1. Tokenize → remove stopwords → stem/lemmatize
2. Compute TF-IDF weights
3. Apply topic model (LDA preferred) if showing thematic structure
4. Reduce to 2D with MDS or t-SNE before plotting document points

---

## Part 5 — Interaction Design Taxonomy

Every visualization system must implement at minimum: **Select**, **Filter**, and **Overview+Detail**.

### Interaction Types (from L12)

| Type | Description | Implementation |
|---|---|---|
| **Select** | Mark items of interest | Hover tooltips, click to highlight, excentric labels |
| **Explore** | Navigate to unseen data | Pan, zoom, scroll, 2D/3D navigation |
| **Reconfigure** | Change arrangement/perspective | Sort, reorder axes, change layout |
| **Encode** | Change visual representation | Toggle chart type, change color mapping, rescale |
| **Abstract/Elaborate** | Adjust detail level | Drill-down, zoom, details-on-demand |
| **Filter** | Show data subsets | Dynamic query sliders, brushing histogram, range selectors |
| **Connect/Link** | Highlight related items | Brushing across multiple linked views |

### Interaction Patterns

**1. Overview + Detail**
Provide a small overview widget (minimap, thumbnail) alongside the main focused view. Use when the dataset has more items or time range than fits in one screen.

**2. Focus + Context (Fisheye)**
Distort the display so the region of interest is magnified in-place while surrounding context remains visible (e.g., Mac Dock magnification effect). Use for spatial and graph data.

**3. Shneiderman's Mantra (mandatory for all systems)**
```
Overview first → Zoom and filter → Details on demand
```
Always implement in this order. The overview must render fast (< 100 ms). Filters update the view continuously.

**4. Brushing and Linking (for multi-view systems)**
When you have ≥ 2 coordinated views showing the same dataset:
- Brushing (selection) in one view automatically highlights the same data items in all linked views.
- This is the foundation of visual analytics — it lets users correlate across dimensions.

**5. Dynamic Query**
Sliders and range controls that instantly update the visible dataset. Requires performant rendering (canvas-based, not DOM-based for large datasets).

---

## Part 6 — Visual Analytics System Architecture

For academic projects that go beyond a single chart, use this multi-view architecture:

### Standard Layout Pattern
```
┌──────────────────────────────────────────────────┐
│  Control Panel (filters, parameters, time range) │
├──────────────────┬───────────────────────────────┤
│  Overview View   │   Main Analysis View           │
│  (minimap /      │   (primary chart type for      │
│   summary stats) │    the data type)              │
├──────────────────┼───────────────────────────────┤
│  Auxiliary View 1│   Auxiliary View 2             │
│  (distribution / │   (temporal / relational)      │
│   histogram)     │                                │
└──────────────────┴───────────────────────────────┘
│  Detail Panel (appears on selection)             │
└──────────────────────────────────────────────────┘
```

**Rules:**
- All views are **coordinated**: selection in one propagates to all others via brushing and linking.
- The overview is always fast to render; details load lazily on demand.
- Use a consistent color scheme across all views to encode the same categorical variable.
- Provide a "reset view" button always.

### Visual Social Media Analytics Pattern (L10)
For social/network/temporal systems, combine:
1. **Network view** (force-directed) — structural relationships
2. **Map view** (geographic) — spatial distribution
3. **Timeline / Streamgraph** — temporal evolution
4. **Text/topic view** (ThemeRiver or word cloud) — content dimension

---

## Part 7 — Color Usage Rules (Strict)

1. **Categorical data**: use distinct hues. Max 8 categories. Use ColorBrewer qualitative palettes.
2. **Quantitative sequential data**: single-hue luminance ramp (light = low, dark = high). Never rainbow.
3. **Quantitative diverging data**: two-hue diverging palette with neutral midpoint (e.g., blue–white–red).
4. **Cyclic data**: cyclic hue palette (e.g., HSL with full rotation).
5. **Background**: use light neutral gray or white to maximize contrast.
6. **Avoid simultaneously displaying saturated colors at spectral extremes** (e.g., red + blue at max saturation).
7. **Pure blue** must not be used for thin lines, small text, or small symbols — it blurs at small sizes.
8. For accessibility: always test palette against deuteranopia simulation. Use color + shape/texture redundancy for critical distinctions.

---

## Part 8 — XAI Visualization (Vis4XAI — L13)

When visualizing machine learning models or explaining model decisions:

**Local explanations** (why did model predict Y for this instance?):
- **Sensitivity analysis**: show gradient heatmap over input features
- **LIME**: display a bar chart of feature contributions for the local linear approximation
- **Attention maps**: overlay attention weights on input (text, image)

**Global explanations** (what did the model learn overall?):
- **Feature importance**: horizontal sorted bar chart
- **Partial dependence plots (PDP)**: effect of one feature on prediction, marginalizing others
- **Decision boundary visualization**: scatter plot of 2D t-SNE embedding with model decision regions colored

**Rules:**
- Always pair model output with a confidence indicator (uncertainty quantification).
- Show both the predicted class and the runner-up class with probabilities.
- Never claim a heatmap is "the reason" — present it as a correlation, not causation.

---

## Part 9 — Implementation Checklist

Before declaring a visualization system complete, verify:

### Data Layer
- [ ] Data is normalized/transformed appropriately (log scale if data spans orders of magnitude)
- [ ] Outliers are handled (either shown distinctly or filtered with user control)
- [ ] Missing values are encoded explicitly (e.g., gray, dotted border), not silently dropped
- [ ] Large datasets are aggregated before rendering (not raw point-per-pixel)

### Visual Layer
- [ ] Chart type matches data type (see Part 4)
- [ ] Visual encoding follows effectiveness ranking (see Part 3)
- [ ] Color scheme follows Part 7 rules
- [ ] No chart junk: no decorative 3D, no moiré patterns, no distorted scales
- [ ] Axes are labeled with units; legend is present if color/size is used
- [ ] Data-ink ratio is maximized (no unnecessary grid lines, borders, fills)
- [ ] Aspect ratio is considered (line charts: bank to 45°)

### Interaction Layer
- [ ] Overview + Detail is implemented (Shneiderman's Mantra)
- [ ] Filter controls update all linked views
- [ ] Hover/selection provides detail-on-demand
- [ ] Reset/clear selection is always available
- [ ] Large datasets use canvas rendering (not SVG DOM) for performance

### Academic Standard
- [ ] All visual choices are justifiable by a design principle from this document
- [ ] The system supports at least 3 distinct analytical tasks (from Step 1)
- [ ] No misleading visual encoding (no truncated axes without annotation, no area ≠ value)
- [ ] Accessible color palette (colorblind-safe)

---

## Part 10 — Anti-Patterns (Never Do These)

| Anti-Pattern | Why It's Wrong | Correct Alternative |
|---|---|---|
| 3D pie chart | Area and depth distort angle perception | 2D pie or stacked bar |
| Dual y-axis with different scales | Implies correlation that may not exist | Two separate charts with small multiples |
| Rainbow colormap for quantitative data | Perceptually non-monotone, misleading boundaries | Single-hue sequential ramp |
| Truncated bar chart (axis not at 0) | Exaggerates differences | Start at 0; annotate if zooming is needed |
| Scatter plot without axis labels | Uninterpretable | Always label axes with variable name + unit |
| Overlapping lines without transparency | Visual clutter, unreadable | Use transparency, or small multiples |
| Force-directed layout for >5000 nodes without aggregation | Performance collapse, visual hairball | Aggregate into communities first |
| Treemap with thin slivers | Non-interactive, unreadable | Squarified treemap algorithm; filter small nodes |
| Animation without user control | Cognitive overload, information lost | Always provide play/pause/scrub |
| Absolute values in choropleth without per-capita normalization | Large areas dominate | Normalize by population or area |

---

## Quick Reference: Chart Picker

```
What is your primary data type?

├── Tabular (rows × columns)
│   ├── 1 numeric variable → Histogram / Box Plot
│   ├── 1 category → Bar Chart
│   ├── 2 numeric → Scatter Plot (+ trend line)
│   ├── 1 category × 1 numeric → Bar Chart / Violin Plot
│   └── Many variables → Scatter Matrix (SPLOM) / Heatmap

├── Temporal
│   ├── Single series → Line Chart
│   ├── Multiple series → Line Chart (small multiples if >8)
│   ├── Proportional categories over time → Streamgraph / ThemeRiver
│   └── Cyclic patterns → Calendar Heatmap / Radial Chart

├── High-Dimensional (≥4 attributes)
│   ├── Show all dimensions → Parallel Coordinates
│   ├── Pairwise correlation → SPLOM
│   ├── Cluster structure → t-SNE + Scatter (2D)
│   └── Per-entity profile → Star Glyph / Radar Chart

├── Hierarchical
│   ├── Structure is primary → Node-Link (radial or orthogonal)
│   └── Quantity is primary → Treemap / Sunburst / Icicle

├── Network / Graph
│   ├── General → Force-Directed Layout
│   ├── DAG / Flow → Sugiyama Layered
│   ├── Dense graph → Adjacency Matrix
│   └── Sequence with long-range links → Arc Diagram

├── Geographical
│   ├── Point events → Scatter Map / Density Heatmap
│   ├── Flows / trajectories → Flow Map (bundled)
│   └── Regional statistics → Choropleth / Cartogram

└── Text / Documents
    ├── Keyword frequency → Word Cloud
    ├── Topic over time → ThemeRiver
    └── Document similarity → t-SNE Scatter of embeddings
```

---

*This skill was synthesized from ARTS1422 Data Visualization lecture notes (L1–L16), ShanghaiTech University, taught in the ViSeer Lab. It encodes principles from Tufte, Shneiderman, Tamara Munzner's visualization framework, and the IEEE VIS research tradition.*
