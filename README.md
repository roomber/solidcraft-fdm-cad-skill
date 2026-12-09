# SolidCraft FDM CAD Skill

An agent skill for designing 3D-printable parametric B-rep geometry in **SolidCraft** via **MCP** (and clients such as Antigravity), enforcing FDM Design for Additive Manufacturing (DfAM) rules.

## What It Enforces

- **Build orientation and bed contact (`Z = 0`):** Sets up Z-up orientation before sketching or extruding, keeps primary loads aligned along XY layer lines, and avoids floating islands.
- **Overhangs and bottom edges:** Keeps unsupported angled faces within 45 degrees from vertical and prefers 45-degree chamfers over fillets on bottom edges touching `Z = 0`.
- **Bores and bridges:** Uses 45-degree teardrop/arch tops for horizontal bores, keeps unsupported bridges short and straight, and isolates risky chamfers or fillets into their own `batch` step.
- **Named parameters and verification:** Uses `parameters.add` for key dimensions and clearances, then verifies geometry with `measure` (`closed: true`, `Z = 0.0` bottom contact) and `screenshot`.

## Repository Layout

- `SKILL.md` — Agent skill definition and workflow instructions.
- `.gitignore` — Ignored editor, temporary, and build/slicer artifacts.
- `LICENSE` — Repository license.

## Usage

1. Place `SKILL.md` in your agent or skill directory (for example, `I:\Projects\AI\Skills\SolidCraft-fdm-skill\SKILL.md` or your agent's skills folder).
2. Connect SolidCraft over MCP (`solidcraft-cli mcp`) with your MCP client.
3. Ask the agent to create or modify a 3D-printable part with named parameters, then inspect the resulting `measure` output, `screenshot`, and slicer preview before printing.

## Disclaimer

Always verify dimensions, fit clearances, overhangs, and slicer toolpaths before 3D printing. Geometry and parameters are provided as-is without warranty.

## License

See [LICENSE](LICENSE).