---
name: sculta-export-pitfalls
description: Use when exporting Sculta models (GLB, STEP, 3MF, STL, OBJ, SVG, BLEND, PNG), exporting multi-part scenes, or debugging common Sculta modeling problems such as boolean cuts, hole patterns, gear meshing, and subdivision.
---

# Sculta export and pitfalls

## Export formats
| Format | Use / notes |
|---|---|
| `.glb` | Web/Blender/Three.js. glTF 2.0 Y-up, sRGB->linear PBR, `alphaMode: BLEND`, transmission and emissive_strength extensions, LSCM UVs via `unwrap()`. |
| `.step` | Analytic B-Rep AP214 (planes, cylinders, cones, spheres, tori). Multi-solid with `--scene`. |
| `.3mf` / `.stl` | 3D printing. For mm models start the script with `units("mm")` so `.3mf`/`.step` declare millimetres. `.3mf` supports multi-object scenes. `.stl`/`.obj` have no unit field. |
| `.obj` | Multi-object `o <name>` with `--scene`. |
| `.svg` | Dimensioned blueprint; supports scene. |
| `.blend` | Via Blender bridge. |
| `.png` | Zero-GPU studio preview (~20-75 KB, ~3 ms). `view`: quad/front/back/right/left/top/iso. |

## Multi-part scenes
Always pass `--scene` (CLI) or `scene: true` (MCP) when a script has several named parts. Never boolean-merge objects just to export them together.
```
units("mm")
base = box(40, 30, 5, z0=0)
pin = cyl(2, 10, z0=5)
```
`sculta eval --strict --scene --out assembly.glb` gives a GLB with two selectable nodes, `base` and `pin`. (A single merged mesh is a separate workflow, issue #68.)

MCP equivalent: `{"code": "...", "strict": true, "scene": true, "out": ["assembly.glb"]}` in a fresh session.

## Translucency and materials
`mat(..., color=(r,g,b[,a]), alpha=, transmission=, ior=, emissive=(r,g,b), emissive_strength=, double_sided=)` for steam, glass, water, lamps. Colors are display sRGB.

## Pitfalls
- **Through-holes:** make the cutter slightly taller than the plate (`cyl(0.5, 1.0)` for a 0.4 plate) to avoid coplanar caps.
- **Hole patterns:** pass `at=[...]` or a comprehension in ONE `cut`/`add` call; disjoint booleans are batched in one pass. Example: `at=[(r*cos(2*pi*i/n), r*sin(2*pi*i/n), 0) for i in range(n)]`.
- **Spur gears:** `gear(z, module=m, h=h, bore=...)` first tooth points +X. Center distance is `m*(z1+z2)/2`. Rotate the second gear about Z by `180/z2` degrees for even `z2`, zero for odd. The 32-sided bore rotates too; turn `cyl(bore,h)` with it for a flush fit, otherwise leave clearance.
- **Smooth revolved/mechanical parts:** `subsurf(1, crease=true)` avoids shrinking sharp rims.
- **Stale exports:** if `sync:` reports stale render/export after an edit, re-export before finishing.
