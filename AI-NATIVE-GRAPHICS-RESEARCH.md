# Native Graphics Research and Direction

**Date:** 2026-11-29 | **Status:** Research and proposed experiment; not implemented or accepted as a production capability.
**Audience:** AI development chats. This is a separate research record, not a human operating manual or a replacement for AI-START-HERE.md.

## Goal box
Improve the quality of lightweight, directly browser-rendered game artwork while reducing human effort. The human describes and approves; AI owns artistic construction, coding, inspection and refinement. Target attractive medium-grade game graphics, not photorealism. Preserve mobile/iPad Safari practicality and function-first development. Do not require the human to manipulate paths, materials, lighting or modeling tools.

## Research history and decisions
- Original Sprite Factory has produced useful small-game assets. Retain its existing image preparation, scene and animation workflows. Use graphics selectively; gameplay and content take priority.
- A separate 3D Game Graphics Workshop was explored, including model rendering and editable project restoration. Its construction direction adds overhead and is not being pursued at present. User expressed intent to discontinue the separate repo; deletion is not part of this research or authorized by this document.
- Advanced CSS/SVG construction studio was considered but deferred: a visual editor does not solve the problem if it transfers artistic work to the human. No new studio or repository is required for this investigation.
- Native graphics can be integrated directly into games as SVG/CSS/JS; no mandatory WebP conversion, sprite sheet or processing step. Retain raster workflow for backgrounds and other artwork where appropriate.
- Current AI-generated native graphics frequently default to rounded boxes, triangles and icon-like silhouettes. More detailed structural construction is possible in principle; actual quality and speed gains remain unverified.
- Libraries such as SVG.js and Paper.js provide construction primitives, not artistic skill. External vector generators and premade assets were considered but are not required for the current direction.

## Current direction: three complementary methods
1. Reference-driven SVG construction: analyze a visual reference for silhouette, proportions, component layout, materials and lighting; reconstruct as meaningful vector geometry rather than merely tracing pixels.
2. AI-generated concept art followed by SVG reconstruction: generate a visual target when no suitable reference exists, then reconstruct in native SVG. Concept art is a production reference, not a shipped dependency.
3. Render-and-refine: actually render the SVG, inspect the resulting image against the reference and intended game size, identify discrepancies, revise and repeat. Never claim inspection without observing the rendered result.

Use SVG as the primary artwork format; CSS for styling and animation and JS for state where justified. Saved source and fixed parameters provide repeatable construction; AI generation itself is not deterministic, and exact pixel identity across browsers is not guaranteed.

## Research leads
The preceding research discussion identified the following resources. These are literature and repository leads, not installed dependencies. Recheck source claims, licenses, availability and benchmark details before relying on them; this record does not independently reproduce their experiments.
- [Chat2SVG (CVPR 2025)](https://chat2svg.github.io/) — [paper](https://openaccess.thecvf.com/content/CVPR2025/papers/Wu_Chat2SVG_Vector_Graphics_Generation_with_Large_Language_Models_and_Image_Diffusion_Models_CVPR_2025_paper.pdf), [repo](https://github.com/m2g-lab/chat2svg). Structured scene/object decomposition, SVG templates, visual correction and diffusion-guided detail enhancement. Study the prompting and refinement method rather than adopting the full GPU pipeline.
- [StarVector](https://github.com/joanrod/star-vector) — image/text-conditioned SVG code generation; relevant to reference-driven reconstruction.
- [RefineSVG](https://arxiv.org/abs/2607.27699) — [repo](https://github.com/liuxiaobo66/RefineSVG). Reported visual-feedback refinement and compact code benchmarks; verify details before quantitative use. Token counts are not file sizes.
- [SVGenius](https://arxiv.org/abs/2506.03139) — [project](https://zju-real.github.io/SVGenius). Evaluation of SVG generation, understanding and editing; useful inspiration for complexity-aware tests.
- Additional unverified workflow leads: [svg-redraw](https://github.com/17Rem/svg-redraw/), [svgsmith](https://github.com/realproject7/svgsmith), [OmniSVG](https://github.com/OmniSVG/OmniSVG).
- Construction references: [SVG.js](https://svgjs.dev/), [Paper.js](https://paperjs.org/). Do not add dependencies without demonstrated value.

## Advanced Native Graphics Protocol v0.1 (experimental)
Treat artwork as a dedicated illustration task. Establish recognizable silhouette, physical proportions, viewpoint and consistent style first. Decompose into functional structural components. Construct curved paths, layered surfaces, projection and occlusion as appropriate. Apply coherent directional lighting, material-specific gradients, shadows and highlights. Add meaningful functional and surface details; avoid decorative complexity for its own sake. Render and inspect at intended display size; correct deficiencies before human approval. Keep source reusable, compact and editable; transparent surroundings where needed. Do not substitute symbolic artwork when detailed artwork is requested.

Proposed quality vocabulary: G1 symbolic (UI icons); G2 illustrated (inventory/small objects); G3 detailed (buildings, spacecraft, machinery); G4 showcase (major artwork with dedicated refinement). These are proposed labels, not validated quality standards.

## Resource targets (provisional, uncompressed source)
| Asset | Target |
|---|---|
| Simple inventory | 1–5 KB |
| Detailed inventory | 5–15 KB |
| Spacecraft | 10–30 KB |
| Detailed building | 15–40 KB |
| Animated machinery | 15–50 KB |
| Complex centerpiece | 30–100 KB |

Measure actual UTF-8 bytes and compressed transfer size where practical. File size does not guarantee runtime performance. Reuse geometry and definitions, limit expensive filters and animated nodes, avoid embedded raster payloads and unnecessary dependencies. Test representative concurrent asset counts and animation on iPad Safari. Record exceptions rather than sacrificing useful visual quality to arbitrary limits.

## NG01 — Native Graphics Quality Investigation (proposed)
No app implementation or roadmap commitment yet. Compare actual outputs, not library feature lists.
Test objects: industrial water processor (mechanical geometry), civilian exploration spacecraft (contoured surfaces), farm building (architecture/materials).
For each, use equivalent subject, viewpoint, target dimensions and display conditions:
- A: existing ordinary prompting baseline.
- B: structured protocol, text only.
- C: structured protocol plus visual reference. Record whether reference is existing or AI-generated; optionally compare both reference sources separately to isolate their effect.
- D: same reference and protocol as C, followed by actual render/inspect/refine cycles. Preserve C before refinement and log iterations.

Record model/tool, prompt, reference provenance, SVG source, rendered preview, dimensions, byte size, production elapsed time, human interaction count/time, visual quality, reference fidelity, recognizability at game size, editability and rendering performance. Compare a controlled modification (e.g. material or proportion change) without rebuilding. Keep reference and preview files separate from shipped assets. Evaluate on actual iPad where possible; mark unavailable measurements unverified.

## Decision gate
Proceed only if the approach delivers meaningfully better artwork with acceptable resource usage and less or comparable human effort than the existing workflow. Human approval is required; no manual artistic construction should be needed. Compare against current Sprite Factory where relevant, not merely against a deliberately weak SVG baseline. If improvement is insufficient, retain limited graphics and existing tools. Do not build a studio unless evidence demonstrates a specific need and the user approves. Apply the established 90% success rule to implementation decisions, not as an invented benchmark score.

## Status and next action
Research direction discussed and user expressed interest in investigating the three methods. NG01 test design is proposed; no experiments, benchmarks, new capabilities or production code changes have been completed. Next: obtain approval for a bounded first comparison, select a reference and test object, preserve baseline, then execute and document results. This direction remains open to revision.
