# Requirements Document

## Introduction

This feature enhances the visual fidelity of the carpet-breaker game's background rendering to achieve photorealistic carpet appearance. The enhancement covers both the field (متن فرش) and the border system (حاشیه), transforming the current simplistic rendering into a rich, multi-layered carpet simulation with knot texture, abrash (natural dye variation), and traditional multi-border motifs. Full realism is prioritized over rendering performance.

## Glossary

- **Field**: The main central area of the carpet (متن فرش) between the borders, where gameplay takes place (between LEFT and RIGHT, TOP and BOT coordinates).
- **Border_System**: The multi-layer border frame surrounding the field, consisting of Inner_Border, Main_Border, and Outer_Border.
- **Outer_Border**: The outermost decorative border band (حاشیه خارجی), adjacent to the kilim/fringe edges.
- **Main_Border**: The widest and most prominent middle border band (حاشیه اصلی), containing the primary floral vine patterns.
- **Inner_Border**: The narrowest border band (حاشیه داخلی) directly adjacent to the field area.
- **Knot_Texture**: A visual simulation of hand-knotted carpet weave, producing a grid-like pattern of small rectangular cells mimicking individual knots.
- **Abrash**: Natural horizontal dye variation bands that occur in hand-dyed carpets, producing subtle shifts in background hue across horizontal zones.
- **Eslimi**: Floral scrollwork motifs (اسلیمی) consisting of curving vine stems with attached leaves and palmette blossoms, used as filler patterns.
- **Filler_Pattern**: Dense background decorative elements (flowers, vines, leaves) that fill spaces between primary motifs in the field.
- **Canvas_Renderer**: The HTML5 Canvas 2D rendering context used for all drawing operations in the game (660×920px).
- **Rosette**: A circular flower motif with radially symmetric petals, used in border decoration.
- **Guard_Stripe**: A thin decorative line running along the edges of each border band to visually separate them.

## Requirements

### Requirement 1: Knot Texture Overlay

**User Story:** As a player, I want the entire carpet surface to display a visible hand-knotted weave texture, so that the game background looks like a real carpet.

#### Acceptance Criteria

1. THE Canvas_Renderer SHALL draw a Knot_Texture overlay across the entire carpet surface (field and all borders) consisting of a repeating grid of small rectangular cells approximately 3–5 pixels wide and 2–4 pixels tall.
2. WHEN rendering the Knot_Texture, THE Canvas_Renderer SHALL apply slight random color variation (±3–8% lightness) between adjacent knot cells to simulate individual yarn bundles.
3. THE Canvas_Renderer SHALL render the Knot_Texture at a low opacity (10–25%) so that underlying patterns and motifs remain clearly visible.
4. WHILE the game is running, THE Canvas_Renderer SHALL render the Knot_Texture as a static overlay that does not animate or shift between frames.

### Requirement 2: Abrash Dye Variation

**User Story:** As a player, I want to see subtle horizontal color variation bands across the carpet field, so that it resembles the natural dye imperfections of a hand-made carpet.

#### Acceptance Criteria

1. THE Canvas_Renderer SHALL render Abrash bands across the Field area as horizontal zones of 30–80 pixels in height with subtle hue/saturation shifts from the base cream color.
2. WHEN rendering Abrash bands, THE Canvas_Renderer SHALL vary the band color within a range of ±5–12% from the base Field color in hue and saturation, producing warm-to-cool transitions.
3. THE Canvas_Renderer SHALL generate between 4 and 8 Abrash bands across the vertical extent of the Field.
4. WHEN rendering Abrash bands, THE Canvas_Renderer SHALL apply soft Gaussian-like transitions (feathered edges) between adjacent bands to avoid hard lines.

### Requirement 3: Dense Floral Field Filler Patterns

**User Story:** As a player, I want the carpet field to be filled with rich, dense floral scrollwork patterns (Eslimi) between the game elements, so that the background looks like an authentic Persian carpet.

#### Acceptance Criteria

1. THE Canvas_Renderer SHALL render Eslimi vine patterns across the entire Field area as curving stems with attached leaf and blossom shapes.
2. WHEN rendering Filler_Pattern elements, THE Canvas_Renderer SHALL draw flowers with visible petal detail including at least 5 petals per blossom and leaf shapes with central vein lines.
3. THE Canvas_Renderer SHALL distribute Filler_Pattern elements at a density where no area larger than 60×60 pixels within the Field remains undecorated.
4. WHEN rendering Filler_Pattern elements, THE Canvas_Renderer SHALL use colors from the carpet palette (laki, olive, gold, ajor, sormei) with slight per-element variation.
5. THE Canvas_Renderer SHALL render Filler_Pattern elements at reduced opacity (30–60%) so they remain visually subordinate to gameplay elements (flowers/blocks, toranj, lachaks).

### Requirement 4: Multi-Layer Border System

**User Story:** As a player, I want to see multiple concentric decorative borders around the playing field with distinct motifs in each, so that the game frame resembles an authentic Persian carpet border system.

#### Acceptance Criteria

1. THE Border_System SHALL consist of three distinct border bands: Outer_Border (8–12px width), Main_Border (28–36px width), and Inner_Border (6–10px width), arranged concentrically from the carpet edge inward.
2. THE Canvas_Renderer SHALL render Guard_Stripe lines (1–2px) between each border band and at the inner/outer edges of each band, using contrasting colors (nokhodi or gold on dark backgrounds).
3. WHEN rendering the Main_Border, THE Canvas_Renderer SHALL draw a continuous floral vine pattern (Eslimi scrollwork) with repeating palmette and leaf motifs along all four sides.
4. WHEN rendering the Outer_Border, THE Canvas_Renderer SHALL draw a repeating geometric or small floral motif pattern along all four sides.
5. WHEN rendering the Inner_Border, THE Canvas_Renderer SHALL draw a simple repeating motif (reciprocal pattern or small rosettes) along all four sides.
6. THE Border_System SHALL use a dark background color (laki-dark or sormei) for the Main_Border and Inner_Border bands, and a contrasting color for the Outer_Border.
7. THE Canvas_Renderer SHALL properly render border corner intersections where horizontal and vertical bands meet, using mitered joins or corner ornament fills.

### Requirement 5: Border Floral Vine Detail

**User Story:** As a player, I want the main border to display detailed, flowing floral vine patterns that look hand-drawn and woven, so that the border feels authentic.

#### Acceptance Criteria

1. WHEN rendering Main_Border vine patterns, THE Canvas_Renderer SHALL draw a continuous undulating stem line with curvature that reverses direction at intervals of 40–80 pixels.
2. WHEN rendering Main_Border vine patterns, THE Canvas_Renderer SHALL attach leaf shapes and flower blossoms alternately along the vine stem at intervals of 20–40 pixels.
3. WHEN rendering Main_Border flower blossoms, THE Canvas_Renderer SHALL draw each blossom with at least 4 petals and a visible center dot.
4. WHEN rendering Main_Border vine patterns, THE Canvas_Renderer SHALL apply the Knot_Texture overlay on top of the border patterns for visual consistency with the field.

### Requirement 6: Gameplay Element Visibility

**User Story:** As a player, I want all interactive game elements to remain clearly visible and distinguishable from the enhanced background, so that gameplay is not impaired by the visual enhancements.

#### Acceptance Criteria

1. THE Canvas_Renderer SHALL render all gameplay elements (ball, paddle, flower blocks, power-ups, toranj, pendants, lachaks, HUD) on top of (after) the background rendering layers.
2. WHILE the game is in any active state (PLAY, READY, PAUSED), THE Canvas_Renderer SHALL maintain a minimum contrast ratio between gameplay elements and the background sufficient for clear visual distinction.
3. IF a Filler_Pattern element overlaps with a gameplay element position, THEN THE Canvas_Renderer SHALL render the gameplay element over the filler pattern without transparency blending.

### Requirement 7: Static Background Pre-rendering

**User Story:** As a developer, I want the complex carpet background to be pre-rendered to an offscreen canvas, so that the per-frame rendering cost is minimized despite full realism.

#### Acceptance Criteria

1. WHEN the game initializes or a level loads, THE Canvas_Renderer SHALL pre-render the complete carpet background (field patterns, abrash, borders, knot texture) to an offscreen canvas buffer.
2. WHILE the game is running, THE Canvas_Renderer SHALL draw the pre-rendered background from the offscreen buffer in a single drawImage call per frame.
3. WHEN the window or canvas dimensions remain unchanged, THE Canvas_Renderer SHALL reuse the existing pre-rendered background buffer without regeneration.
4. IF the game level changes, THEN THE Canvas_Renderer SHALL regenerate the background buffer only if the background design varies between levels.
