# Changelog

## 3.4.0 — 2026-12-08
- Added optional reference-image modeling QA gates informed by an audit of Yorus `blender-image-to-3d`: calibrated matching cameras, measured silhouette/landmarks, realistic gameplay pixel size, and a world-registered comparison that catches false success from bounding-box recropping.
- Preserves non-destructive Blender HQ/GAME workflow and Roblox-specific mesh/import checks; requires honest visibility of inferred geometry and separately verified Studio results. No untested fixed IoU or polycount tolerance imported.
- Evaluated Sculta v0.4.6 as a possible **static procedural mesh producer**; warned that importing existing GLB into Sculta loses its image textures, existing UVs, rig/animation. Does not install Sculta, replace Blender, or bundle any GPL/third-party code.
- Added one opt-in routing line to `SKILL.md` and a lazy reference file; UV-guided texturing, audit scripts, tests and dependencies unchanged.

## 3.3.0 — 2026-11-30
- Added a concise, optional **UV-guided image-texturing** reference. Blender UV layout + registered curvature/material guide + permitted style reference can help generate painted color atlases without replacing existing procedural/hand-painted workflows.
- Requires in-3D seam and registration QA, editable source/masks and Roblox Studio GAME export checks; prohibits treating image-derived height/roughness/metalness as physically trustworthy by default.
- Clarified Roblox PBR map inputs (ColorMap, NormalMap, RoughnessMap, MetalnessMap) and normal orientation; added only one line to the `SKILL.md` reference routing. No external third-party skill or extra dependency installed.

## 3.2.0 — 2026-11-22
- Added progressive references for **rarity/art direction**, native Roblox **VFX** and **audio/SFX**; retained the compact `SKILL.md` core and all previous vehicle/geometry rules.
- Clarified `SurfaceAppearance` emissive mask security (`PluginSecurity`) versus scriptable `EmissiveStrength`/`EmissiveTint`, ColorMap modulation and fixed versus moving patterns.
- Added 3D/particle/Beam/Trail VFX selection, RGBA/flipbook workflow, measured multiplayer/mobile performance guidance and a single-hero vertical slice.
- Added a concise export **Visual & gameplay Pass / Fail / Unverified** gate and updated English/French READMEs.
- No arbitrary particle/draw-call cap or guarantee of Blender/Studio results; Python audit scripts remain unchanged.

## 3.1.2 — 2026-11-21
- Added precise vehicle finishing guidance based on evaluated GAME Subsurf geometry, one-to-one seams and unexpected internal boundary checks.
- Added a six-zone macro inspection checklist for headlights, lips/rockers, wheel liners, vents, mirrors and diffuser/reflections.
- Clarified recessed boost/exhaust/intake cavities, cosmetic tilt baked into vertices and functional VFX mount orientations.
- Prevented false-positive magenta leak tests by keeping emitters inside liner/underfloor cavities.
- Added Blender MCP viewport cleanup after Cycles batch renders; `SKILL.md` and audit scripts are unchanged.
- No changes to the underlying mesh budget or asset audit code.

## 3.1.1 — 2026-11-20
- GLB audit automatically creates the destination directory when `--output` is nested.
- GLB preflight now separates `errors` from non-blocking `warnings`: `--strict` fails only for errors such as over-budget meshes, broken indices and missing local texture files.
- Scan node TRS scales and matrices for negative/mirrored or non-unit transforms; warn for Studio inspection rather than claiming automatic failure.
- Strengthened GLB index checking and added synthetic regression tests for CLI strict behavior, output folders, texture availability and transforms.
- The skill's artistic and quality rules are unchanged; actual Blender/Roblox Studio validation remains necessary.

## 3.1.0 — 2026-11-20
- Added optional internal magenta vehicle leak test and explicit macro QA on the GAME export geometry.
- Recommended one material per customizable mesh, deliberate part splitting, UV0 within [0,1], and verification of imported hierarchy.
- Expanded glTF/Roblox pitfalls guidance for emission, axes/scale, UVs, primitives and extensions without imposing unverified importer behavior.
- Blender audit now supports `--collection` and `--include-hidden`, skips hidden meshes by default, and warns for scale, multi-material and UV bounds.
- Added dependency-free `.glb` preflight audit plus synthetic unit tests; CI now runs them.
- Documented asset/version/export directory conventions for safe non-destructive work.

## 3.0.0 — 2026-11-20

- Repackaged as a standalone GitHub-ready Agent Skill with cross-agent install instructions.
- Preserved compact, creative-first core rules and optional progressive references.
- Added reusable vehicle, skins, environment and other-assets guidance.
- Clarified Roblox's **per-mesh** 20k-triangle limit and HQ/GAME/optional MOBILE.
- Included Blender scene audit, dependency-free skill validator, GitHub CI, FR/EN docs and MIT license.
