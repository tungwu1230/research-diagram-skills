# Conference Diagram Style Reference (distilled from NeurIPS 2025 figures)

The prevailing look: **"Soft Tech & Scientific Pastels"** — light desaturated backgrounds organize complexity; saturation is reserved for the most critical elements. Clean modularity + clear left-to-right narrative flow.

## Color

**Zone / grouping backgrounds** (very light pastels, ~10–15% opacity):
- Cream `#F5F5DC` (warm, academic) · Ice blue `#E6F3FF` (clean, technical) · Mint `#E0F2F1` (soft, organic) · Pale lavender `#F3E5F5` (modern)
- Alternative: white background + colored dashed border (minimalist, common in theory papers)

**Module fills** (medium saturation, pastel fill + stronger border of same hue):
- Pale blue `#E6F3FF` / border `#4A90D9` · Mint `#E0F2F1` / `#2A9D8F` · Pale orange `#FFF3E0` / `#E76F51` · Pale yellow `#FFF9E0` / `#E9C46A`
- Semantic convention: **warm tones = trainable/active**, **cool tones/grey = frozen/static**
- High saturation (red `#D62828`, gold) strictly reserved for loss, error, ground truth, or final output

## Shapes

- **Process nodes:** rounded rectangles, corner radius 5–10px (the ~80% default)
- **Tensors/data:** 3D stacks/cuboids for volume; flat grids for matrices/tokens; **cylinders only for databases/buffers/memory**
- **Grouping:** solid border = physical component; **dashed border = logical stage, scope, or optional path**
- Macro-micro pattern: light container for the global view + zoomed-in breakout box for one module

## Lines & Arrows

- Orthogonal/elbow connectors for network architectures; curved/Bezier for system logic and feedback loops
- **Solid grey/black (1.5–2pt) = main data flow; dashed = auxiliary** (gradients, skip connections, feedback)
- Operators (⊕ add, ⊗ concat/multiply) placed directly on the line or intersection
- Label arrows with the payload they carry ("plan", "critique ✗", "pass ✓")

## Typography & Icons

- Module labels: **bold sans-serif** (Roboto/Helvetica); details regular sans-serif
- Math variables (x, θ, τ, 𝓛): **italic serif** — never sans-serif
- State icons: 🔥/⚡ trainable, ❄️/🔒 frozen · Operation icons: 🔍 inspect, ⚙️ compute · Content: 📄 text, 💬 prompt, 🖼️ image thumbnail

## Domain vibes

| Domain | Vibe | Signature elements |
|---|---|---|
| Agent / LLM | Illustrative, friendly, cartoony | Cute 2D robot avatars, chat bubbles, document cards |
| CV / 3D | Spatial, dense, geometric | Camera frustums, ray lines, point clouds, RGB axis coding |
| Theory / Optimization | Minimal, textbook | Circle nodes, manifolds, grayscale + one accent (gold or blue) |

## Amateur tells (avoid)

PowerPoint default blue/orange with heavy black outlines · serif module labels · random 2D/3D mixing (2D logic + 3D tensors is fine) · saturated primary backgrounds for grouping · same line style for data flow and gradient flow
