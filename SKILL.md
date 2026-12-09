---
name: solidcraft-fdm-cad
description: >
  Design 3D-printable FDM parts in SolidCraft via MCP with strict overhang,
  chamfer, wall-thickness, tolerance, parametric (`parameters.add`), batching,
  and `measure`/`screenshot` verification rules.
---

# SolidCraft FDM 3D Print Skill (via MCP)

Use this skill whenever designing or modifying 3D-printable parts in **SolidCraft** through an MCP client (such as Google Antigravity, Claude, or Cursor). Every geometry decision must balance functional intent with reliable FDM printing without unintended overhangs or fragile edges.

## 1. Orientation & Bed Contact (`Z = 0`)
- Lock the primary print orientation and a flat build-plate reference before building features.
- Keep the lowest point of the part on `Z = 0.0` so the first layer has solid bed adhesion.
- Avoid floating islands or disconnected overhangs mid-air; either rest features on the bed, connect them cleanly to existing solid geometry, or split the part into printable segments.

## 2. Overhangs, Chamfers & Fillets
- Treat overhangs steeper than **45° from vertical** as high-risk unless explicitly designed with support or split into segments.
- Prefer **45° chamfers** over **fillets** on bottom/underside edges that flare outward—fillets start nearly horizontal and tend to sag or droop on FDM printers.
- Add chamfers or fillets on top/stress-concentrating edges where appropriate, keeping underside overhang angles print-friendly.

## 3. Horizontal Holes, Bridges & Walls
- For horizontal bores/holes, add a **teardrop** or chamfered apex at the top so the ceiling prints cleanly without sagging.
- Keep unsupported horizontal bridges short; use chamfers or sacrificial bridge geometry for recessed pockets/counterbores on undersides.
- Define minimum wall thicknesses explicitly (typically `>= 1.2 mm` for general shells, `>= 2.0 mm` for structural/load-bearing parts) and fit clearances (`~0.15–0.35 mm` depending on part size and nozzle/material).

## 4. SolidCraft MCP Workflow (`parameters.add`, `batch`, `measure`, `screenshot`)
- **Use named parameters (`parameters.add`)**: Put key dimensions (wall thickness, clearance, outer size, hole diameter, chamfer size) into SolidCraft's parameter tree via `parameters.add` instead of hardcoding magic numbers everywhere.
- **Batch cleanly**: Build features step by step (sketches, constraints, extrude/revolve, cuts) using `batch` / `execute`, and isolate risky chamfers or fillets in their own `batch` call so a single kernel failure does not roll back core geometry.
- **Verify geometry and visuals**: Always run `measure` to verify `closed: true`, sensible volume, and bounding-box alignment (`min Z = 0.0`), and capture a `screenshot` to visually inspect overhang angles, hole orientation, and bed contact before finishing.

## 5. Final Handoff Summary
When concluding a design task, briefly report:
1. Chosen print orientation and `Z = 0` bed contact.
2. Key parameters added via `parameters.add` and critical clearances/wall thicknesses.
3. Overhang / chamfer / hole-geometry choices and any slicer/support notes.
4. `measure` and `screenshot` verification results.