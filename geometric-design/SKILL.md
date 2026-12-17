---
name: geometric-design
description: Plan and inspect geometric logos, nested compositions, UI proportions, and source-backed audits in ChatGPT WebUI; probe actual runtime/renderer capabilities, distinguish exact from inferred φ, and produce verifiable handoffs rather than invented test passes.
---

# Geometric Design · WebUI

**EXPERIMENTAL ALPHA technical preview.** Supported technical workflow only. No independent blind recognition review or matched-agent creative-uplift proof (T3/T4 `NOT_EVALUATED`).

**Read [bundled canonical policy](references/geometry-policy.md) first.** This skill works with this folder alone. It bundles one tool, `scripts/golden/arcs.mjs`, for golden-ratio paths. It never assumes the rest of the portable engine, a Node process, a browser or an image renderer is available in the ChatGPT session.

## Specialist routing

1. **Symbol construction / repair:** lock user geometry and reference; check connected foreground, counters and true source circle-vs-ellipse semantics. The current portable engine supports only a bounded inert SVG subset and white-painted, not transparent, counters.
2. **Composition:** preserve hierarchy and reading order, create genuinely different region-tree families unless exact reference fidelity is requested; name intentional φ/diagonal relationships rather than decorating with post-hoc golden overlays.
3. **Standalone source audit:** report actual source digest, field-linked metrics and declared constraints. A visual match to φ without source provenance is **inferred**, never established design intent. No automatic modification of approved artwork.
4. **Responsive UI tokens:** bounded ratio-based typography, spacing, modal sizes and touch targets; content at 320/390/768/1280/1920 and 200% text takes precedence over ratios; verify actual browser output if possible.
5. **Grammar and QA:** enforce split/align/focal/safe-zone/rhythm/vary rules and distinguish mathematical, pixel, accessibility and human-creative evidence. Owner-approved Spacing Option 0 preserves existing CSS. The composition contract now references the shipped rem-based `gap-card` token (~12.944px at root16; ~25.888px at root32); a declared model is not a measured browser layout.

## Golden arc gate (every golden-ratio path, every time)

Whenever a logo, symbol or outline is meant to follow the golden ratio, calculate it, then prove it. An eyeball pass or a circle drawn on top afterwards is not proof.

1. **Lock one base radius R.** Every arc uses `R / φ^n`, n a whole number (`node scripts/golden/arcs.mjs ladder --base R`). A radius that has no n does not belong in the drawing.
2. **Calculate joins, never drag them.** For an arc between two known circles, run `bridge --base R --step N --a x,y,r --b x,y,r`. It gives the centre and both tangent points. Pick the solution on the correct side; add `--side-a outside` or `--side-b outside` where the new circle sits outside that circle. No solution means another step or a moved circle, not a freehand patch.
3. **Export true `A` arcs and tangent lines** with at least 4 decimals. No Béziers (`C S Q T`), no elliptical arcs, strokes already outlined.
4. **Check the final file:** `node scripts/golden/arcs.mjs check FILE.svg --base R --overlay NEW.svg --report NEW.json`. List intended sharp tips with `--corners "x,y x,y"`; every other join must be tangent within 1°, every radius within 0.5% of its rung.
5. **On FAIL, fix and run it again.** Each `off-ladder` finding names the nearest golden radius. Recalculate the joins after changing a radius. Do not loosen a tolerance or declare a corner to hide a kink.
6. **Open the overlay and the render**, then hand over the SVG with the report: base, steps used, result. `GEOMETRY_OK` proves the construction only. Looks, recognition and small sizes still need eyes and the owner's approval.

Say "golden ratio" about a path only with a `GEOMETRY_OK` report made with a declared `--base`. With no Node runtime, or only a PNG, report the gate as `NOT_EVALUATED`. Deliberate optical corrections off the ladder are allowed only if the owner agrees, and then the mark is described as "golden ratio with optical corrections".

Worked example: a bulge built as R 219.8, 107.1, 219.8 looked pinched. 219.8 / 107.1 = 2.05, which is no rung. `bridge` gave 135.84 (R / φ) with joins at (98.28, 50.93) and (110.90, 152.73), and the check passed.

## Capabilities and handoff

Probe tools and permissions **actually available**: source bytes/file hashes, Node.js 22+, optional installed free Inkscape/browser, screenshot inspection and repo access. Only report what really executed. Do not inspect sealed private holdouts, confidential project art, or credentials without explicit separate authorization. Without a runnable engine, present scope/constraints and a concrete **local-agent handoff**, never a fabricated CLI log or visual PASS:

- Source file, revision/digest and relevant private-data boundaries.
- Frozen layout/logo reference, expected geometry, supported and unsupported features, exact proposed versus owner-approved changes.
- Portable skill install source: `AVANT-ICONIC/skills/geometric-design/` (a separate install, not implicitly available here).
- Command(s), input/output paths, renderer viewports/sizes and actual required verification evidence.
- Open blockers and exact next operation; no automatic source overwrite, release or merge.

A real imported PNG alone offers pixel-visible measurements but not exact original vector radii. Real screenshots and browser interaction are required for render/functional acceptance; independent human judgement is required for recognizability claims. Existing presentation and single-agent quality skills keep their own responsibilities. No paid API, autonomous background work or Universal Gauntlet integration.

The vendored shared policy is pinned by `sync-manifest.json`; run `node verify-sync.mjs` when Node 22+ exists. Actual canonical cross-repo comparison uses the manifest's immutable portable-source commit, never an unverified floating branch.
