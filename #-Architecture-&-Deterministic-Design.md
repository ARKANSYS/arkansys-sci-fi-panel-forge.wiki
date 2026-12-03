
## 1. Design Principles
Both `panel_forge.py` and `prop_forge.py` follow three strict systems-engineering rules:
1. **Strict Seed Determinism**: Every generator instantiates an isolated `random.Random(seed)` instance rather than mutating global RNG state. Identical parameters produce byte-identical RGBA buffers across Linux, macOS, and Windows.
2. **Zero External Telemetry or Asset Fetching**: Both tools operate 100% offline with zero network sockets, cloud calls, or external texture downloads.
3. **Sub-10ms Headless Throughput**: Procedural geometry is rasterized directly via Pillow's C-backed `ImageDraw` primitives, rendering a full 5-prop suite (`768×768` RGBA) in **< 7 ms** on modern x86_64 CPUs.

---

## 2. Style Extraction Pipeline (`extract_style`)
In `prop_forge.py`, `extract_style(path)` enables single-click visual cohesion between custom hull textures and 3D props:
1. Downsamples the reference image to a fixed `96×96` RGB grid (`O(1)` bounded memory).
2. Computes mean channel intensity (`R, G, B`) to derive the base hex palette.
3. Evaluates Rec. 601 perceived luminance (`0.299R + 0.587G + 0.114B`) across the sample grid to calibrate bevel contrast (`[0.35, 1.00]`).

---

## 3. Isometric Geometry & Perspective Armor (`v1.2`)
`draw_iso_crate` constructs 3D cargo containers using true 2:1 isometric projection vectors:
- **Primary Faces**: Top stacking socket (`1.0 + 0.25 * bevel` highlight), left lit face (`0.85`), and right shaded face (`0.60 - 0.14 * bevel`).
- **Perspective-Aligned Side Armor Bays (`v1.2`)**: Inset quads (`ins = 0.22`) interpolate along each diamond face's true diagonal vectors rather than axis-aligned bounding boxes, paired with diagonal cross-bracing ribs and 4-point corner rivets.
- **Reinforced Vertical Corner Bumpers**: Heavy chamfered caps anchor the left, center, and right vertical edges, accented with procedural hazard chevrons and status LEDs.

---

## 4. Resolution Scaling (`1×` to `4×`)
All coordinates, line widths, and bevel offsets scale linearly via `mult` (`1` = `768×768`, `2` = `1536×1536`, `4` = `3072×3072`), preserving crisp edges for 2D game sprites, isometric RPG tilesets, and PBR albedo/detail maps.
