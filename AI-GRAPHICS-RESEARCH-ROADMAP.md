# Graphics Production — Research Roadmap v1.0

Date: 2026-11-29
Audience: AI development agents
Status: User-approved research direction; native modular feasibility accepted for spacecraft, characters, structures and interactive scenes; integrated feasibility accepted (F03f 56/56 iPad Safari). No production implementation authorization.
Canonical home: Sprite Factory, main. This living roadmap supersedes the earlier proposed research sequence, not existing production contracts.

## Goal Box
Minimize human time and effort required to produce attractive, reliable, lightweight 2D game graphics. The human describes intent and approves appearance; AI constructs, integrates, renders where possible, inspects and corrects. Target good 1990s/early-2000s game quality, not photorealism or maximum polish. Reserve richer artwork chiefly for backgrounds and visually important scenes. Function first; graphics should be a byproduct of game development whenever practical. Mobile/iPad Safari practicality matters; offline operation is not a priority. Avoid mandatory desktop tools, manual drawing, path editing, frame alignment or modeling. This goal is open to revision by the user.

## Primary research deliverable — AI construction instructions
User clarification: do not create a new Sprite Factory feature for these investigations. Sprite Factory is both the retained working graphics workshop and the central AI graphics knowledge library. The default deliverable of each successful investigation is a tested, reusable AI-facing Markdown construction protocol for direct integration into the target game's or application's design elements. Any future workshop feature requires a separate user decision, not an automatic research outcome.

Each protocol should specify method selection, inputs, construction steps, reference examples, source patterns, animation and state binding, resource constraints, visual verification, limitations, failure modes and fallback methods. Link accepted protocols from AI-START-HERE.md. Distinguish experimental instructions from user-accepted production instructions. Keep examples reusable across themes and projects; do not require the human to perform artwork construction. Use existing Sprite Factory tools only when they materially simplify the task.

## Repository decisions and evidence
- **Sprite Factory:** retain as primary workshop and research home. Preserve working image preparation, WebP export, scene composition, hotspots, editable scene projects, animation assembly and game export contracts. Do not develop new graphics tooling as part of this research; a separately approved future enhancement should preferably be a function here, not a new workshop or repo.
- **Idle World:** adopt its accepted native SVG/CSS/JS approach as the default candidate for suitable objects. [Production guide](https://github.com/ErikEhresman-ST1987/idle-world/blob/main/NATIVE-GRAPHICS-GUIDE.md); [accepted source snapshot](https://github.com/ErikEhresman-ST1987/idle-world/tree/bd424d64a6e58d04319095d7e434988a5f417a7e/games/space-enterprise). X03c-1 user accepted graphics and localized animations; economics reported working. 30 facility SVGs, 34,687 characters of matched markup, excluding shared CSS; not a transfer-size or performance benchmark. Advanced industrial gameplay accepted without additional verification. Do not claim independent visual inspection.
- **Game Graphics Workshop:** [historical foundation](https://github.com/ErikEhresman-ST1987/game-graphics-workshop/blob/main/docs/project-foundation.md). Model rendering, WebP exports and fox project restoration demonstrated, but original model creation remains friction. Deprioritize 3D construction and separate workshop development. Preserve repository; no deletion or migration authorized.
- [Earlier native graphics research](AI-NATIVE-GRAPHICS-RESEARCH.md) remains supporting evidence and technical protocol. Its pre-Idle World status does not negate the later production acceptance.

## Method selection
| Method | Preferred use | Evidence/status |
|---|---|---|
| Native SVG + CSS + JS | Buildings, machinery, equipment, vehicles, local motion | User-accepted in Idle World |
| Reference-driven advanced SVG | More complex silhouettes, material detail, important objects | Proposed comparison |
| Programmatic pixel art (Canvas or compact SVG) | Retro characters, animals, small sprites, animation | New research candidate |
| Modular 2D construction | Related buildings, vehicles, reusable parts | User-accepted isolated Farpoint Rift feasibility |
| AI-generated raster + existing Sprite Factory | Detailed backgrounds, portraits, interiors, story art, complex sprites | Established workflow |
| Hybrid layered scenes | Raster scenery plus native objects, sprites, hotspots and UI | Existing components; evaluate integration as needed |

Choose the simplest effective method for the actual game. CSS handles styling and local motion; JS binds state. Do not introduce an engine or library merely to draw assets. Use raster when it is faster or visually superior. Do not force a single aesthetic across all games. Pixel art is optional, not a mandated style. Preserve gameplay, save logic and economics.

## Research projects (proposed order A, B, C; revise with approval)
### NG-A — Advanced SVG quality
Purpose: establish whether richer native graphics justify extra AI production effort without increasing human work.
Subjects: industrial water processor first; then civilian exploration spacecraft and farm building if useful.
Compare A0 ordinary native prompting (use representative Idle World source as baseline where comparable), A1 structured geometry/material/light protocol, A2 same protocol with visual reference, A3 same reference plus actual render-inspect-refine. Distinguish existing references from AI-generated concept art; retain each variant. Match subject, viewpoint, size and display conditions. Test one controlled change such as material or proportions. Record whether improvements are noticeable at game size. Reference-driven reconstruction is not yet a proven Idle World step.
Leads: [Chat2SVG](https://chat2svg.github.io/), [StarVector](https://github.com/joanrod/star-vector), [SVGenius](https://zju-real.github.io/SVGenius). See earlier research for additional leads. Study techniques before adopting dependencies.

### NG-B — Programmatic retro sprites
Purpose: test whether AI can create consistent animated sprites without image generation or manual frame alignment.
Subjects: farmer walk; chicken walk and peck (named clips); small civilian spacecraft. Start with one subject. Compare compact pixel matrices, palette/mask templates and layered drawing functions as appropriate; Canvas or SVG rendering; fixed parameters and seed only if randomness is useful. Preserve authored identity, anchor, dimensions, palette and silhouette across frames. Use nearest-neighbor scaling where appropriate. Verify playback, transitions, loops and transparency. Compare against existing Sprite Factory frame workflow, including human effort. Export only if needed; preserve existing animation metadata contracts or propose explicit adapter.
External leads from discussion, not independently validated: [pixel-sprite-generator](https://github.com/zfedoran/pixel-sprite-generator), [FablePixel](https://github.com/mountaindrowner/FablePixel), [pixel-asset-gen](https://github.com/MozeeB/pixel-asset-gen), [PixelForge](https://github.com/KodoRe/pixel-forge). Verify availability, source, license, actual outputs and dependencies before relying on any. Do not assume these projects satisfy our needs.

### NG-C — Modular 2D construction
Purpose: reduce repeated construction and improve visual consistency without a human-operated kitbashing tool.
Subjects: several related buildings and civilian spacecraft. Compare individually authored graphics against shared SVG groups/symbols or JS drawing functions. Define reusable roof/wall/window/machinery or hull/engine/cockpit components, consistent coordinate system, attachment points, projection, palette and lighting. Test variation, part replacement, localized animation and unique IDs. Measure initial setup cost separately from marginal cost per asset. Avoid generic lookalikes and premature abstraction. Reuse only when demonstrated beneficial.

## Shared experiment protocol
1. Obtain approval for the smallest bounded experiment; establish a fair baseline and target display size.
2. AI constructs source and a minimal preview or integrates into a suitable game without changing unrelated functionality. Keep experiments isolated from production; no new repository required.
3. Preserve source, prompts, reference provenance, model/tool, version, rendered previews and variants. Record actual human actions/time, AI elapsed time where measurable, iteration count, source UTF-8 bytes, compressed transfer if measured, dependencies and exported sizes where relevant.
4. Inspect actual render at game size and larger size; check recognizability, coherent style, animation stability, clipping, transparency and editability. If render inspection is unavailable, disclose it and request focused device feedback. Never claim an unobserved result.
5. Test representative concurrent assets and motion on iPad Safari; measure performance when practical. Source size is not runtime memory or speed. Respect reduced motion; avoid excessive animated nodes and filters. Use earlier provisional size guidance as context, not rigid limits.
6. Compare against the simplest working alternative, not a deliberately weak baseline. Record qualitative user approval separately from quantitative results. Mark missing measurements unverified.
7. Present a concise result and recommendation: document a direct construction protocol, refine, retain as optional, or discontinue. Obtain user approval before production changes.

## Decision gates
- Success means acceptable game-size appearance, reliable construction and animation, low human involvement, manageable resource use, easy revision and practical integration.
- Prioritize human effort and game usefulness over maximum visual fidelity. Apply established 90% success rule to implementation decisions; do not invent probability or benchmark scores.
- A technique that works directly in game code does not need a workshop feature. Add a Sprite Factory function only when repeated use reveals a concrete workflow gap, with demonstrated benefit, bounded scope, compatible contracts and regression checks.
- Human operating instructions belong in the tool UI; repository documentation is AI-facing. Preserve existing workflows. No new editor, external dependency, separate repo, or production code change without explicit approval.

## Research status and next action
| Project | Status | Next |
|---|---|---|
| NG-A | Direction approved; execution pending | Propose first controlled water processor comparison |
| NG-B | Direction approved; execution pending | Define first sprite comparison after NG-A or when user reprioritizes |
| NG-C | Spacecraft, characters, structures and interactive scenes accepted in isolated Farpoint Rift tests | [Spacecraft](AI-MODULAR-SVG-CONSTRUCTION.md), [characters](AI-MODULAR-CHARACTER-CONSTRUCTION.md), [Native modular structures and interactive scenes](AI-NATIVE-SCENE-INTEGRATION.md); integrated feasibility accepted; target-game verification required |

Maintain a short results record per experiment with baseline, variants, evidence, limitations, user decision and next action. Update this roadmap only when direction or status changes. Original roadmap creation did not execute experiments; subsequent spacecraft evidence is linked above.
