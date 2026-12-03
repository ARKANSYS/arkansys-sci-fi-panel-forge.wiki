
Welcome to the official documentation wiki for the **ARKANSYS Procedural Sci-Fi Suite**, engineered by **ARKANSYS Pty Ltd (ACN 701 650 795)** in Melbourne, Victoria, Australia.

This repository provides two deterministic, zero-network procedural asset generators built in pure Python + Pillow (`PIL`):
1. **`panel_forge.py` (`v2.0`)**: Generates high-contrast, tileable sci-fi hull plates, bevelled structural panels, hazard trims, and status LED grids (`768×768` up to `3072×3072` RGBA PNGs).
2. **`prop_forge.py` (`v1.2`)**: Extracts dominant color palettes and contrast profiles from reference textures (`extract_style`) and synthesizes style-matched 3D isometric sci-fi props—including reinforced cargo crates with perspective-aligned side armor bays, cross-bracing ribs, corner bumpers, rivets, bollards, railings, and equipment racks.

---

## Quick Start

### Requirements
- Python **3.10+**
- `Pillow` (`pip install pillow`)
- Standard-library `tkinter` (for interactive GUI preview; `--bench` runs completely headless)

### Run Interactive GUI
```bash
python3 panel_forge.py
python3 prop_forge.py
```

### Run Headless Deterministic Benchmark
```bash
python3 panel_forge.py --bench
python3 prop_forge.py --bench
```

---

## Wiki Contents
- **[[Architecture & Deterministic Design]]** — Seeded PRNG isolation, isometric projection math, style-extraction heuristics, and performance ceilings.

---

## Attribution & Researcher Verification
- **Organization**: [ARKANSYS Pty Ltd](https://arkansys.dev) (ACN 701 650 795)
- **Principal Architect**: Jesse ([ORCID: 0009-0009-5156-4360](https://orcid.org))
- **License**: MIT License
