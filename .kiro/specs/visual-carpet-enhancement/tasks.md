# Implementation Plan: Visual Carpet Enhancement

## Overview

Transform the carpet-breaker game's flat background into a photorealistic, multi-layered Persian carpet simulation. Implementation follows an incremental approach: establish the offscreen buffer system first, then build individual texture/pattern generators, then wire everything together. All code lives in the single HTML file (`golchin-game (2).html`) using JavaScript with Canvas 2D.

## Tasks

- [ ] 1. Set up geometry constants and color utilities
  - [ ] 1.1 Add updated border geometry constants and color palette entries
    - Add `OUTER_BORDER_W`, `MAIN_BORDER_W`, `INNER_BORDER_W`, `TOTAL_BORDER` constants
    - Update `TOP`, `BOT`, `LEFT`, `RIGHT`, `FW` to use the new `TOTAL_BORDER = 50` value
    - Add any missing palette entries (`C.lakiD`, `C.oliveD`, `C.nokhodi`) if not present
    - _Requirements: 4.1, 4.6_

  - [ ] 1.2 Implement `hexToRGB` and `rgbToHSL` color conversion utilities
    - Add `hexToRGB(hex)` function to parse hex color strings to `{r, g, b}`
    - Add `rgbToHSL(r, g, b)` function to convert RGB to `{h, s, l}` (h in degrees)
    - These are used by AbrashGenerator's `shiftColor` method
    - _Requirements: 2.2_

  - [ ]* 1.3 Write unit tests for color conversion utilities
    - Test `hexToRGB` with known hex values (e.g., `#FF0000` → `{r:255, g:0, b:0}`)
    - Test `rgbToHSL` for known conversions (red → h:0, pure white → l:1.0)
    - Test round-trip consistency
    - _Requirements: 2.2_

- [ ] 2. Implement BackgroundRenderer module (offscreen buffer orchestrator)
  - [ ] 2.1 Create the `BackgroundRenderer` object with buffer management
    - Implement `init()` to create offscreen canvas (660×920), store context
    - Implement `getBuffer()` to return the canvas element
    - Implement `needsRegeneration(levelNum)` comparing `currentLevel` and `dirty` flag
    - Implement `regenerate(levelNum)` stub that clears the buffer, calls `drawBaseFills`, and sets flags
    - Implement `drawBaseFills(bCtx)` to fill field area with `C.cream` and border areas with dark backgrounds
    - _Requirements: 7.1, 7.3, 7.4_

  - [ ]* 2.2 Write property test for conditional background regeneration
    - **Property 13: Conditional Background Regeneration**
    - Verify that calling `needsRegeneration` with the same level returns `false` after a successful `regenerate`
    - Verify that calling `needsRegeneration` with a different level returns `true`
    - **Validates: Requirements 7.4**

- [ ] 3. Implement KnotTextureGenerator module
  - [ ] 3.1 Create the `KnotTextureGenerator` object with `render(ctx, x, y, w, h)` method
    - Implement grid-based rendering with cells of ~4×3 px and 0.5px gap
    - Apply per-cell random lightness variation (±5%) with slight warm tint
    - Render at low opacity (15%) using `globalAlpha`
    - _Requirements: 1.1, 1.2, 1.3, 1.4_

  - [ ]* 3.2 Write property test for knot cell dimensions
    - **Property 1: Knot Cell Dimensions Within Bounds**
    - Verify `CELL_W` is in range [3, 5] and `CELL_H` is in range [2, 4]
    - **Validates: Requirements 1.1**

  - [ ]* 3.3 Write property test for knot cell color variation
    - **Property 2: Knot Cell Color Variation Within Range**
    - Verify that generated lightness variations fall within ±3–8% of base
    - **Validates: Requirements 1.2**

- [ ] 4. Implement AbrashGenerator module
  - [ ] 4.1 Create the `AbrashGenerator` object with `render(ctx, fieldX, fieldY, fieldW, fieldH)` method
    - Implement `generateBandHeights(totalH, count)` to distribute field height into 4–8 bands (30–80px each)
    - Implement `shiftColor(baseHex, hueDelta, satDelta)` using hexToRGB/rgbToHSL utilities
    - Render bands with linear gradients for feathered/soft transitions between adjacent bands
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

  - [ ]* 4.2 Write property tests for abrash band generation
    - **Property 3: Abrash Band Heights Within Range** — every band height in [30, 80] px
    - **Property 4: Abrash Band Count Within Range** — band count in [4, 8]
    - **Property 5: Abrash Color Shift Within Range** — hue/sat shifts within ±5–12%
    - **Validates: Requirements 2.1, 2.2, 2.3**

- [ ] 5. Checkpoint - Ensure base layers work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 6. Implement EslimiGenerator module (field filler patterns)
  - [ ] 6.1 Create the `EslimiGenerator` object with vine generation logic
    - Implement `generateVines(fx, fy, fw, fh)` to create ~12 undulating vine paths
    - Implement `drawVine(ctx, vine)` to draw stem lines from point arrays
    - Attach leaf/blossom elements at 20–40px intervals along each vine
    - Clip rendering to field area using `ctx.clip()`
    - Render at 45% opacity
    - _Requirements: 3.1, 3.3, 3.5_

  - [ ] 6.2 Implement `drawLeaf` and `drawBlossom` methods for Eslimi elements
    - `drawLeaf(ctx, el)`: quadratic-curve leaf shape with central vein line
    - `drawBlossom(ctx, el)`: 5–7 petals via ellipses with center dot, palette colors
    - Use colors from `[C.laki, C.olive, C.gold, C.ajor, C.sormei]` with per-element randomization
    - _Requirements: 3.2, 3.4_

  - [ ]* 6.3 Write property tests for Eslimi generation
    - **Property 6: Eslimi Pattern Coverage Density** — every 60×60 sub-region has at least one element
    - **Property 7: Eslimi Blossom Petal Count** — every blossom has ≥5 petals
    - **Property 8: Filler Pattern Palette Conformance** — colors within ±15% lightness of palette
    - **Validates: Requirements 3.2, 3.3, 3.4**

- [ ] 7. Implement BorderRenderer module
  - [ ] 7.1 Create the `BorderRenderer` object with background fills for all three border bands
    - Implement `drawOuterBorder(ctx)`: fill with `C.nokhodi`, add repeating geometric triangle motifs
    - Implement `drawMainBorder(ctx)`: fill with `C.lakiD` on top/left/right sides
    - Implement `drawInnerBorder(ctx)`: fill with `C.sormei`, add small rosette motifs
    - _Requirements: 4.1, 4.4, 4.5, 4.6_

  - [ ] 7.2 Implement `drawBorderVine` method for main border vine patterns
    - Generate undulating stem with direction reversals every 40–80px
    - Attach leaf and blossom elements at 20–40px intervals
    - Implement `drawBorderLeaf(ctx, x, y, angle, size)` and `drawBorderBlossom(ctx, x, y, size)`
    - Blossoms have 4–6 petals with center dot
    - Draw vine on top, left, and right sides
    - _Requirements: 4.3, 5.1, 5.2, 5.3_

  - [ ] 7.3 Implement `drawGuardStripes` and `drawCorners` methods
    - Draw 1.5px guard stripes between border bands using `C.nokhodi` and `C.gold`
    - Draw corner ornament fills (rosettes) at border intersections
    - _Requirements: 4.2, 4.7_

  - [ ]* 7.4 Write property tests for border rendering
    - **Property 9: Border Band Width Constraints** — outer [8,12], main [28,36], inner [6,10]
    - **Property 10: Border Vine Reversal Intervals** — reversals every 40–80px
    - **Property 11: Border Vine Element Spacing** — attachments every 20–40px
    - **Property 12: Border Blossom Petal Count** — at least 4 petals + center
    - **Validates: Requirements 4.1, 5.1, 5.2, 5.3**

- [ ] 8. Checkpoint - Ensure all generators work
  - Ensure all tests pass, ask the user if questions arise.

- [ ] 9. Integration and render pipeline wiring
  - [ ] 9.1 Wire `BackgroundRenderer.regenerate()` to call all generators in layer order
    - Update the `regenerate(levelNum)` method to call in order: `drawBaseFills` → `AbrashGenerator.render` → `EslimiGenerator.render` → `BorderRenderer.render` → `KnotTextureGenerator.render`
    - Pass correct geometry coordinates to each generator
    - _Requirements: 7.1, 5.4, 6.1_

  - [ ] 9.2 Modify the existing `render()` function to use the pre-rendered buffer
    - Replace inline background drawing code with `ctx.drawImage(BackgroundRenderer.getBuffer(), 0, 0)`
    - Keep fringe, kilim, lachak, gameplay elements rendering after the buffer draw
    - Ensure gameplay elements render on top of the background (correct z-order)
    - _Requirements: 6.1, 6.2, 6.3, 7.2_

  - [ ] 9.3 Hook `BackgroundRenderer.init()` and regeneration into game lifecycle
    - Call `BackgroundRenderer.init()` during game startup
    - Call `BackgroundRenderer.regenerate(level)` in `startGame()` / level transition code when `needsRegeneration` returns true
    - _Requirements: 7.1, 7.3, 7.4_

- [ ] 10. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design
- All code is added to the single HTML file — no separate modules or build steps
- The knot texture overlay renders last (Layer 5) to cover both field and borders per Requirement 5.4
- The `BackgroundRenderer` is the only integration point with the existing render loop

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["1.3", "2.1"] },
    { "id": 2, "tasks": ["2.2", "3.1", "4.1"] },
    { "id": 3, "tasks": ["3.2", "3.3", "4.2"] },
    { "id": 4, "tasks": ["6.1", "7.1"] },
    { "id": 5, "tasks": ["6.2", "6.3", "7.2", "7.3"] },
    { "id": 6, "tasks": ["7.4", "9.1"] },
    { "id": 7, "tasks": ["9.2", "9.3"] }
  ]
}
```
