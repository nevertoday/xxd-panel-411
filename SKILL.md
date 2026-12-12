---
name: xxd-panel-411
description: "XXD Panel 411｜Lazy Marker Monologue: keeps the photograph above and redraws its subject below as blunt, rounded forms in a relaxed personified pose acting out one wry thought. Thick, wobbly black marker lines and hard-edged flat fills form a loose doodle, with occasional colour spills. Photo-derived hues become bright and saturated; warm and cool complements clash with a small warm-red accent. Three handwritten lines sit at upper left, the scene to the right below, and a broad blank strip separates them above a gridded colour band at the bottom. The thought is lazy and self-mocking, not a life lesson, and takes its title from an object, action or place in the photo. Text may be in any language; Chinese uses simplified characters. Outputs PNG top-bottom comparisons, design-only images or phone/tablet/desktop/watch wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-411 or asks for a lazy marker doodle, wry thought or naive flat-colour scene from a photo."
---

# XXD Panel 411

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph intact; the lower half distils its subject and setting into blunt, rounded, naive big shapes, acting out one relaxed, personified inner thought. Draw with thick, blunt, wobbly black marker lines and hard-edged flat fills; let a few fills spill past their outlines. Take the hues from the photograph, then push them to a bright, highly saturated range, setting warm and cool complements against each other with a small warm-red accent. Place the largest element, a three-line handwritten thought, at the upper left. Set the scene right of centre along the lower third, balancing it diagonally against the words. Leave one continuous broad blank strip between text and picture, and let a gridded colour band bleed across the bottom as the ground. Keep the words lazy and self-mocking rather than reflective; take their title from a concrete object, action or place in the photograph. Text may be in any language; Chinese, when used, is in simplified characters. Keep the treatment contemporary and naively drawn, with the photograph above and the doodle below. Reject life lessons, decorative additions in the blank strip, delicate or polished linework, realistic rendering, crowded text, and any layout that loses the clear split between photo and drawing.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-411/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-411-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
