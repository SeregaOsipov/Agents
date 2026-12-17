---
name: scientific-slides
description: Guides creation and revision of scientific, modeling, and leadership presentations (editable PowerPoint .pptx, Google Slides-compatible decks, and PDFs) using Seyens Method visual communication principles, a unified dark theme canvas, Open Sans sans-serif typography, and mandatory rendered-slide visual QA.
---

# Scientific & Research Capabilities Slides (Seyens Method™)

## Purpose
This skill governs how to design, generate, and visually verify scientific and executive presentations (e.g., modeling capability overviews, director briefings, program reviews). It enforces clear message architecture (**Seyens Method™** by Dr. Jernej Zupanc), a cohesive **Dark Theme** visual system, **Open Sans** sans-serif typography, accurate institutional naming, and automated PDF/PNG slide inspection.

---

## 1. Core Design Principles (Seyens Method™)

Apply these four pillars on every content slide:

1. **Assertion / Action Titles (Conclusion-First)**
   - Every content slide title MUST state the main finding, capability, or takeaway as a complete, concrete statement (not a vague topic label).
   - *Bad:* `"WRF-Chem Model Overview"` or `"Inverse Modeling"`
   - *Good:* `"WRF-Chem resolves 3 km Gulf transport and Doha-scale plume chemistry"`
2. **One Core Message Per Slide & Telegraphic Bullets**
   - Limit bullets to **<= 12–14 words** each using a **bold 2–4 word lead phrase** followed by a crisp quantitative or physical claim.
   - Strip raw source-code identifiers, CLI flags, and namelist keys (e.g., avoid `aer_ra_feedback=1`, `rn_iodg_ddep_opt=3`, `--source-term`, backticks) from executive slides; translate them into physical mechanisms (`"Two-way aerosol radiative feedback"`, `"Two-film air-sea iodine exchange"`).
3. **Visual Hierarchy & Signal-to-Noise Ratio**
   - Dedicate **45–55%** of slide width to genuine scientific evidence (live model output plots, 4K GPU renders, clean architecture tables) and keep text cards spacious (~`24–30%` whitespace/breathing room).
   - **No decorative corner clutter**: do not place boxed organizational acronyms (e.g., `QEERI · ESC`) in the top-right header, which triggers spellcheck squiggles and adds visual noise. Put clean attribution subtly in the footer.
   - **Restrained functional color**: avoid rainbow-colored borders or thick solid header bars inside every card. Use a single neutral border (`#233554`) and reserve `1–2` accent colors strictly for semantic hierarchy (e.g., Cyan `#38BDF8` for technical/architecture, Teal `#2DD4BF` for operational strengths, Amber `#FBBF24` sparingly for key highlights).
4. **Data-Driven Figures**
   - Generate plots from real verified NetCDF/JSON outputs or high-resolution renders (`EarthCupola` `4K`), never fake or placeholder charts.
   - Render plots with matching dark-theme facecolors so they integrate seamlessly onto the dark slide canvas without harsh white boxes.

---

## 2. Visual System: Dark Theme & Typography

### Default Theme: Cohesive Dark Canvas (`#0B132B`)
Prefer the **Dark Theme** across **all slides** by default unless an external conference/sponsor template mandates white slides or print handouts make dark ink strictly infeasible:

| Role | Hex | Usage |
| :--- | :--- | :--- |
| Slide & Plot Canvas | `#0B132B` | Unified full-bleed background across title, overview, model, and capability slides |
| Elevated Card / Panel | `#131F3D` | Text cards, KPI strips, and table header/row contrast |
| Alternating Table Row | `#101A33` / `#152242` | Zebra-striped dark comparison tables |
| Subtle Card Border | `#233554` | `0.75 pt` card/table hairlines |
| Primary Text | `#F8FAFC` | Slide titles, bold bullet leads, KPI numbers |
| Body / Muted Text | `#CBD5E1` | Bullet descriptions and table cells |
| Dim Metadata / Footer | `#94A3B8` | Captions, axis labels, slide numbers, institutional footer |
| Accent 1 (Primary Cyan) | `#38BDF8` | Kickers, technical capability bars, primary badges |
| Accent 2 (Operational Teal) | `#2DD4BF` | Key strengths bars, operational readiness indicators |
| Accent 3 (Highlight Amber) | `#FBBF24` | Cover divider, selected high-priority highlights |

### Typography: Sans-Serif `Open Sans`
- Use **`Open Sans`** everywhere (`python-pptx` shapes/tables, `matplotlib`, and `PIL` image annotations):
  - Local TTFs: `/usr/share/fonts/open-sans/OpenSans-{Regular,Semibold,Bold,Italic}.ttf`
  - `matplotlib` config: `"font.sans-serif": ["Open Sans", "Liberation Sans", "DejaVu Sans"]`, `"mathtext.fontset": "stixsans"` (ensures crisp Unicode superscripts/subscripts like `m s⁻¹` and `Bq m⁻²` without missing-glyph warnings).
- Standard slide sizes (`16:9` widescreen `13.333" × 7.500"`):
  - Action title: `21–22 pt Bold` (two lines max; if wrapped cleanly, `<= 21 pt` to keep header height consistent).
  - Card kicker: `10–11 pt Bold`, uppercase.
  - Body bullets: `11–12 pt` (`Bold` lead + `Regular` detail), generous paragraph spacing (`space_after >= 5 pt`).
  - Footer & captions: `9–9.5 pt`.

---

## 3. Institutional Naming Standard (QEERI / HBKU)

- Always use **`Environment Center`** (`Environment Center, QEERI (HBKU)` or `Qatar Environment & Energy Research Institute (QEERI), HBKU`).
- **Never** write *"Environment & Sustainability Center"* or *"ESC"*.

---

## 4. Technical Build & Google Slides Workflow

1. **Environment**
   - Always use the dedicated `py312` Mamba environment (`/home/osipovs/apps/miniforge3/envs/py312/bin/python`) with `python-pptx`, `matplotlib`, `Pillow`, `netCDF4`, and `geopandas`.
2. **Editable Output First**
   - Build native vector shapes, tables, text boxes, and embedded transparent/canvas-matched PNGs via `python-pptx` (compatible with PowerPoint, LibreOffice Impress, and **Google Slides** import without flattening text into uneditable bitmaps).
3. **PDF Export & Mandatory Visual QA**
   - Convert `.pptx` -> `.pdf` and rasterize every slide to PNG for visual inspection:
     ```bash
     libreoffice --headless --convert-to pdf <deck>.pptx --outdir <out_dir>
     pdftoppm -png -r 150 <out_dir>/<deck>.pdf <preview_dir>/slide
     ```
   - Open **every single rendered PNG** (`slide-1.png` .. `slide-N.png`) using `read_file` to verify:
     - Zero text clipping, box overflow, or overlapping titles/pills.
     - Crisp `Open Sans` rendering in LibreOffice (`pdfinfo` + visual check).
     - Seamless dark canvas contrast (`#0B132B`) with zero leftover white figure frames or corner badges.
     - Zero occurrences of deprecated terms (e.g., `\bESC\b`, `Sustainability`) or raw code syntax.
4. **Google Drive Delivery Note**
   - If `gws` / `rclone` / `gdrive` CLI auth is unavailable in the workstation environment, deliver both the native editable `.pptx` (ready for direct drag-and-drop upload -> *"Open with Google Slides"*) and `.pdf`.
