# Land of Lands — V120.0 release candidate
Baseline: V118.0. Save schema remains v1. No assets or existing music replaced.

## V119 — contact and cinematic finish
- Resolve the cosmetic impact anchor from the fresh pre-recoil limb or held-weapon sweep. Rapier's capsule result classifies physical, assisted and unavailable hits; ranged impacts use a target anchor. Hit awards and existing combat rules remain authoritative.
- Short-weapon lunge standoff is weapon-specific (.90 m bare, 1.0 m daggers, 1.1 m short sword); larger targets receive proportional clearance. Long sword retains 1.2 m, spear uses 1.45 m. These are presentation/lunge adjustments, not collision-controller replacement.
- Four independent pooled impact bursts. Elemental palettes, dispersion and lift; assisted hits are intentionally restrained and have no literal contact spark. The existing elemental burst uses the pre-recoil anchor; lightning chaining remains supported. Audio impact noise is filtered by element and lowered for assisted hits.
- Primary held-weapon trail follows sampled weapon transforms for six supported melee types. Dual daggers currently show the primary blade trail (both blades are sampled for contact); shield is not physically audited. Trails and sparks reduce with quality/motion settings.
- Retuned ambient balance for daylight and wet weather; preserves original scenery, time-of-day, light/fog architecture and native tone mapping. Not a new HDR/bloom pipeline.

## V120 — controls, camera and frame-cost
- Pinch ownership limited to two contacts; remaining contact rebases to drag; cancellation/reset clears pointer captures without tap navigation. Wheel units normalised. Joystick radius follows rendered dimensions. Heavy/guard have one held pointer owner and pressed visual state. Keyboard activation of heavy no longer leaves charge latched.
- Camera avoids trees overlapping the lens, immediately reduces obscuring foliage on camera snap, and respects manual orbit grace / reduced motion for boss and conversation framing. Existing collision clearance remains intact.
- Effect quality propagates to contact sparks, trails and weather particle budget; performance export includes contact audit counters and quality tier. No claimed device frame-rate uplift without physical device benchmark.
- Existing roster, transformations, 175 clips per model, tower content, navigation, save schema, assets and licensed credits are retained.
- Known boundaries: no new Polyfork models; no full rigid-body combat migration; actual mobile hardware, independent commercial licence audit, broad subjective visual acceptance and public deployment pending.

## Installation
Web: extract the WEB_UPLOAD archive at the GitHub Pages publish root (not into an extra directory), retain relative paths and .nojekyll, commit/push. Back up your deployed V118. Use a normal HTTPS web server, not file://. Source: npm ci, npm test, npm run build, npm run verify:release. Studio: studio.html.
