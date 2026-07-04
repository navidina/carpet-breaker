# Technical Design: Visual Carpet Enhancement

## Overview

This design describes the architecture for transforming the carpet-breaker game's background from a simplistic flat rendering into a photorealistic, multi-layered carpet simulation. The solution uses an offscreen canvas pre-rendering strategy to achieve visual richness without impacting per-frame performance.

## Architecture

### High-Level Rendering Pipeline

The enhanced background is composed of multiple visual layers, all pre-rendered to a single offscreen `HTMLCanvasElement` buffer. During gameplay, the main render loop draws this buffer with a single `drawImage()` call, followed by dynamic gameplay elements.

```
┌─────────────────────────────────────────────────────┐
│            Offscreen Background Canvas               │
│                                                      │
│  Layer 1: Base Fill (field cream + border darks)     │
│  Layer 2: Abrash Bands (field only)                  │
│  Layer 3: Eslimi Filler Patterns (field only)        │
│  Layer 4: Multi-Layer Border System                  │
│  Layer 5: Knot Texture Overlay (entire surface)      │
└─────────────────────────────────────────────────────┘
          │
          ▼  drawImage() per frame
┌─────────────────────────────────────────────────────┐
│              Main Canvas (660×920)                    │
│                                                      │
│  Background buffer (single draw call)                │
│  Fringe + Kilim (top/bottom edges)                   │
│  Lachaks (quarter-circle corners)                    │
│  Flowers/Blocks (gameplay targets)                   │
│  Toranj + Pendants (bounce obstacles)                │
│  Drops (power-ups)                                   │
│  Paddle                                              │
│  Balls                                               │
│  Sparks + Combo Displays                             │
│  HUD                                                 │
└─────────────────────────────────────────────────────┘
```



### Geometry Updates

The border system expands from the current single 34px band to a multi-layer system totaling 50px:

```
Current:  BORDER = 34
Proposed: OUTER_BORDER = 10px | MAIN_BORDER = 32px | INNER_BORDER = 8px
          Total = 50px
```

Updated geometry constants:

```javascript
const OUTER_BORDER_W = 10;  // Outermost decorative band
const MAIN_BORDER_W  = 32;  // Primary vine pattern band
const INNER_BORDER_W = 8;   // Innermost simple motif band
const TOTAL_BORDER   = OUTER_BORDER_W + MAIN_BORDER_W + INNER_BORDER_W; // 50px

const TOP  = FRINGE_H + KILIM_H + TOTAL_BORDER;   // 26 + 14 + 50 = 90
const BOT  = H - FRINGE_H - KILIM_H;              // 920 - 26 - 14 = 880
const LEFT = TOTAL_BORDER;                         // 50
const RIGHT = W - TOTAL_BORDER;                    // 610
const FW = RIGHT - LEFT;                           // 560
```

## Components

### 1. BackgroundRenderer Module

Orchestrates the offscreen canvas generation and provides the cached buffer.

```javascript
const BackgroundRenderer = {
  buffer: null,           // OffscreenCanvas or HTMLCanvasElement
  bufferCtx: null,        // 2D context of the buffer
  currentLevel: -1,       // Track which level was rendered
  dirty: true,            // Flag for regeneration

  init() {
    this.buffer = document.createElement('canvas');
    this.buffer.width = W;
    this.buffer.height = H;
    this.bufferCtx = this.buffer.getContext('2d');
    this.regenerate(1);
  },

  regenerate(levelNum) {
    const bCtx = this.bufferCtx;
    // Clear
    bCtx.clearRect(0, 0, W, H);
    // Layer 1: Base fills
    this.drawBaseFills(bCtx);
    // Layer 2: Abrash bands (field only)
    AbrashGenerator.render(bCtx, LEFT, TOP, FW, BOT - TOP);
    // Layer 3: Eslimi filler patterns
    EslimiGenerator.render(bCtx, LEFT, TOP, FW, BOT - TOP, levelNum);
    // Layer 4: Border system
    BorderRenderer.render(bCtx);
    // Layer 5: Knot texture overlay (whole carpet area)
    KnotTextureGenerator.render(bCtx, 0, TOP - TOTAL_BORDER, W, BOT - TOP + TOTAL_BORDER);

    this.currentLevel = levelNum;
    this.dirty = false;
  },

  drawBaseFills(bCtx) {
    // Field cream background
    bCtx.fillStyle = C.cream;
    bCtx.fillRect(LEFT, TOP, FW, BOT - TOP);
    // Border backgrounds (rendered by BorderRenderer)
  },

  getBuffer() {
    return this.buffer;
  },

  needsRegeneration(levelNum) {
    return this.dirty || this.currentLevel !== levelNum;
  }
};
```



### 2. KnotTextureGenerator Module

Generates a static knot-weave texture pattern rendered as a semi-transparent overlay.

```javascript
const KnotTextureGenerator = {
  CELL_W: 4,       // Knot cell width (3-5px)
  CELL_H: 3,       // Knot cell height (2-4px)
  OPACITY: 0.15,   // Overlay opacity (10-25%)

  render(ctx, x, y, w, h) {
    ctx.save();
    ctx.globalAlpha = this.OPACITY;

    const cols = Math.ceil(w / this.CELL_W);
    const rows = Math.ceil(h / this.CELL_H);

    for (let row = 0; row < rows; row++) {
      for (let col = 0; col < cols; col++) {
        // Per-cell lightness variation: ±3-8% from neutral
        const variation = (Math.random() * 0.10 - 0.05);  // -5% to +5%
        const brightness = Math.floor(128 + variation * 255);
        const cellX = x + col * this.CELL_W;
        const cellY = y + row * this.CELL_H;

        ctx.fillStyle = `rgb(${brightness},${brightness - 8},${brightness - 12})`;
        ctx.fillRect(cellX, cellY, this.CELL_W - 0.5, this.CELL_H - 0.5);
      }
    }
    ctx.restore();
  }
};
```

**Algorithm Details:**
- Each knot cell is a small rectangle (4×3 px default) with a 0.5px gap simulating inter-knot spacing
- Color variation is applied per-cell using a random lightness offset within ±3-8%
- Slight warm tint (reduced green/blue) simulates wool yarn characteristics
- The texture is rendered once at low opacity (15%) and cached in the offscreen buffer

### 3. AbrashGenerator Module

Produces horizontal dye variation bands across the field area.

```javascript
const AbrashGenerator = {
  render(ctx, fieldX, fieldY, fieldW, fieldH) {
    const bandCount = 4 + Math.floor(Math.random() * 5); // 4-8 bands
    const bandHeights = this.generateBandHeights(fieldH, bandCount);
    let currentY = fieldY;

    ctx.save();
    for (let i = 0; i < bandCount; i++) {
      const bandH = bandHeights[i];
      const hueShift = (Math.random() * 0.14 - 0.07);      // ±7% hue
      const satShift = (Math.random() * 0.12 - 0.06);      // ±6% saturation

      // Create gradient for feathered edges
      const grad = ctx.createLinearGradient(0, currentY, 0, currentY + bandH);
      const bandColor = this.shiftColor(C.cream, hueShift, satShift);
      const prevColor = i > 0 ? this.getBandColor(i - 1) : C.cream;

      grad.addColorStop(0, prevColor);
      grad.addColorStop(0.2, bandColor);
      grad.addColorStop(0.8, bandColor);
      grad.addColorStop(1, bandColor);

      ctx.fillStyle = grad;
      ctx.fillRect(fieldX, currentY, fieldW, bandH);
      currentY += bandH;
    }
    ctx.restore();
  },

  generateBandHeights(totalH, count) {
    // Distribute field height into bands of 30-80px each
    const heights = [];
    let remaining = totalH;
    for (let i = 0; i < count; i++) {
      const minH = Math.max(30, remaining / (count - i) - 25);
      const maxH = Math.min(80, remaining / (count - i) + 25);
      const h = Math.max(30, Math.min(80, minH + Math.random() * (maxH - minH)));
      heights.push(Math.round(h));
      remaining -= heights[i];
    }
    // Adjust last band to fill remaining space
    heights[count - 1] += remaining;
    return heights;
  },

  shiftColor(baseHex, hueDelta, satDelta) {
    // Convert hex to HSL, apply shifts, return CSS color string
    const rgb = hexToRGB(baseHex);
    const hsl = rgbToHSL(rgb.r, rgb.g, rgb.b);
    hsl.h = (hsl.h + hueDelta * 360) % 360;
    hsl.s = Math.max(0, Math.min(1, hsl.s + satDelta));
    return `hsl(${hsl.h}, ${hsl.s * 100}%, ${hsl.l * 100}%)`;
  }
};
```



### 4. EslimiGenerator Module

Generates procedural floral vine patterns (Eslimi scrollwork) to fill the field background.

```javascript
const EslimiGenerator = {
  VINE_COUNT: 12,        // Number of vine stems across the field
  ELEMENT_SPACING: 30,   // Average spacing between leaves/blossoms (20-40px)
  OPACITY: 0.45,         // Filler opacity (30-60%)
  COLORS: [C.laki, C.olive, C.gold, C.ajor, C.sormei],

  render(ctx, fieldX, fieldY, fieldW, fieldH, levelNum) {
    ctx.save();
    ctx.globalAlpha = this.OPACITY;

    // Clip to field area
    ctx.beginPath();
    ctx.rect(fieldX, fieldY, fieldW, fieldH);
    ctx.clip();

    const vines = this.generateVines(fieldX, fieldY, fieldW, fieldH);
    for (const vine of vines) {
      this.drawVine(ctx, vine);
    }
    ctx.restore();
  },

  generateVines(fx, fy, fw, fh) {
    const vines = [];
    const spacing = fw / this.VINE_COUNT;

    for (let i = 0; i < this.VINE_COUNT; i++) {
      const baseX = fx + spacing * (i + 0.5);
      const vine = {
        points: [],
        elements: []  // {type:'leaf'|'blossom', x, y, angle, size}
      };

      // Generate vine path as a series of cubic bezier control points
      let y = fy;
      let amplitude = 15 + Math.random() * 20;
      let frequency = 0.02 + Math.random() * 0.01;
      let phase = Math.random() * Math.PI * 2;

      while (y < fy + fh) {
        const x = baseX + Math.sin(y * frequency + phase) * amplitude;
        vine.points.push({ x, y });

        // Attach element at spacing intervals
        if (vine.points.length % Math.round(this.ELEMENT_SPACING / 4) === 0) {
          const angle = Math.cos(y * frequency + phase) * frequency * amplitude;
          vine.elements.push({
            type: Math.random() < 0.5 ? 'leaf' : 'blossom',
            x, y,
            angle: angle + (Math.random() - 0.5) * 0.5,
            size: 4 + Math.random() * 6,
            color: this.COLORS[Math.floor(Math.random() * this.COLORS.length)]
          });
        }
        y += 4;
      }
      vines.push(vine);
    }
    return vines;
  },

  drawVine(ctx, vine) {
    // Draw stem
    ctx.strokeStyle = C.olive;
    ctx.lineWidth = 1.2;
    ctx.beginPath();
    for (let i = 0; i < vine.points.length; i++) {
      const p = vine.points[i];
      i === 0 ? ctx.moveTo(p.x, p.y) : ctx.lineTo(p.x, p.y);
    }
    ctx.stroke();

    // Draw attached elements
    for (const el of vine.elements) {
      if (el.type === 'leaf') {
        this.drawLeaf(ctx, el);
      } else {
        this.drawBlossom(ctx, el);
      }
    }
  },

  drawLeaf(ctx, el) {
    ctx.save();
    ctx.translate(el.x, el.y);
    ctx.rotate(el.angle);
    ctx.fillStyle = el.color;
    ctx.beginPath();
    ctx.moveTo(0, -el.size);
    ctx.quadraticCurveTo(el.size * 0.7, 0, 0, el.size);
    ctx.quadraticCurveTo(-el.size * 0.7, 0, 0, -el.size);
    ctx.fill();
    // Central vein
    ctx.strokeStyle = C.oliveD;
    ctx.lineWidth = 0.5;
    ctx.beginPath();
    ctx.moveTo(0, -el.size * 0.8);
    ctx.lineTo(0, el.size * 0.8);
    ctx.stroke();
    ctx.restore();
  },

  drawBlossom(ctx, el) {
    ctx.save();
    ctx.translate(el.x, el.y);
    ctx.rotate(el.angle);
    const petalCount = 5 + Math.floor(Math.random() * 3); // 5-7 petals
    ctx.fillStyle = el.color;
    for (let i = 0; i < petalCount; i++) {
      const a = (i / petalCount) * Math.PI * 2;
      ctx.beginPath();
      ctx.ellipse(
        Math.cos(a) * el.size * 0.4,
        Math.sin(a) * el.size * 0.4,
        el.size * 0.35, el.size * 0.18,
        a, 0, Math.PI * 2
      );
      ctx.fill();
    }
    // Center dot
    ctx.fillStyle = C.gold;
    ctx.beginPath();
    ctx.arc(0, 0, el.size * 0.15, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  }
};
```



### 5. BorderRenderer Module

Renders the three-layer border system with vine patterns, guard stripes, and corner treatments.

```javascript
const BorderRenderer = {
  render(ctx) {
    // Draw borders on all four sides (top, left, right)
    // Note: bottom edge is bounded by BOT which has no border below it
    this.drawOuterBorder(ctx);
    this.drawMainBorder(ctx);
    this.drawInnerBorder(ctx);
    this.drawGuardStripes(ctx);
    this.drawCorners(ctx);
  },

  drawOuterBorder(ctx) {
    const ow = OUTER_BORDER_W;
    // Background fill - contrasting nokhodi color
    ctx.fillStyle = C.nokhodi;
    // Top
    ctx.fillRect(0, TOP - TOTAL_BORDER, W, ow);
    // Left
    ctx.fillRect(0, TOP - TOTAL_BORDER, ow, BOT - (TOP - TOTAL_BORDER));
    // Right
    ctx.fillRect(W - ow, TOP - TOTAL_BORDER, ow, BOT - (TOP - TOTAL_BORDER));

    // Repeating small geometric motif (reciprocal triangles)
    this.drawOuterMotifs(ctx);
  },

  drawMainBorder(ctx) {
    const offset = OUTER_BORDER_W;
    const mw = MAIN_BORDER_W;
    // Background fill - dark laki
    ctx.fillStyle = C.lakiD;
    // Top
    ctx.fillRect(offset, TOP - TOTAL_BORDER + offset, W - 2 * offset, mw);
    // Left
    ctx.fillRect(offset, TOP - TOTAL_BORDER + offset, mw, BOT - (TOP - TOTAL_BORDER + offset));
    // Right
    ctx.fillRect(W - offset - mw, TOP - TOTAL_BORDER + offset, mw,
                 BOT - (TOP - TOTAL_BORDER + offset));

    // Vine pattern along each side
    this.drawBorderVine(ctx, 'top');
    this.drawBorderVine(ctx, 'left');
    this.drawBorderVine(ctx, 'right');
  },

  drawInnerBorder(ctx) {
    const offset = OUTER_BORDER_W + MAIN_BORDER_W;
    const iw = INNER_BORDER_W;
    // Background fill - sormei
    ctx.fillStyle = C.sormei;
    // Top
    ctx.fillRect(offset, TOP - iw, W - 2 * offset, iw);
    // Left
    ctx.fillRect(offset, TOP - iw, iw, BOT - TOP + iw);
    // Right
    ctx.fillRect(W - offset - iw, TOP - iw, iw, BOT - TOP + iw);

    // Small rosettes along inner border
    this.drawInnerMotifs(ctx);
  },

  drawBorderVine(ctx, side) {
    // Generate undulating vine along the specified side
    const mw = MAIN_BORDER_W;
    const offset = OUTER_BORDER_W;
    let startX, startY, endX, endY, perpOffset;

    if (side === 'top') {
      startX = offset + mw;
      startY = TOP - TOTAL_BORDER + offset + mw / 2;
      endX = W - offset - mw;
      endY = startY;
    } else if (side === 'left') {
      startX = offset + mw / 2;
      startY = TOP - TOTAL_BORDER + offset + mw;
      endX = startX;
      endY = BOT;
    } else {
      startX = W - offset - mw / 2;
      startY = TOP - TOTAL_BORDER + offset + mw;
      endX = startX;
      endY = BOT;
    }

    // Vine stem with reversals every 40-80px
    const isHorizontal = (side === 'top');
    const length = isHorizontal ? (endX - startX) : (endY - startY);
    const amplitude = mw * 0.25;  // Vine undulation amplitude
    const reversalInterval = 50 + Math.random() * 30; // 40-80px
    const elementInterval = 25 + Math.random() * 15;  // 20-40px

    ctx.save();
    ctx.strokeStyle = C.olive;
    ctx.lineWidth = 1.5;
    ctx.beginPath();

    let dist = 0;
    let lastElementDist = 0;
    while (dist < length) {
      const t = dist / length;
      const wave = Math.sin(dist / reversalInterval * Math.PI) * amplitude;
      let px, py;

      if (isHorizontal) {
        px = startX + dist;
        py = startY + wave;
      } else {
        px = startX + wave;
        py = startY + dist;
      }

      dist === 0 ? ctx.moveTo(px, py) : ctx.lineTo(px, py);

      // Attach elements at intervals
      if (dist - lastElementDist >= elementInterval) {
        const angle = isHorizontal
          ? Math.cos(dist / reversalInterval * Math.PI) * 0.5
          : Math.sin(dist / reversalInterval * Math.PI) * 0.5;

        if (Math.random() < 0.5) {
          this.drawBorderLeaf(ctx, px, py, angle, 5 + Math.random() * 3);
        } else {
          this.drawBorderBlossom(ctx, px, py, 4 + Math.random() * 3);
        }
        lastElementDist = dist;
      }
      dist += 3;
    }
    ctx.stroke();
    ctx.restore();
  },

  drawBorderBlossom(ctx, x, y, size) {
    ctx.save();
    ctx.translate(x, y);
    const petals = 4 + Math.floor(Math.random() * 3); // 4-6 petals
    ctx.fillStyle = C.ajor;
    for (let i = 0; i < petals; i++) {
      const a = (i / petals) * Math.PI * 2;
      ctx.beginPath();
      ctx.ellipse(
        Math.cos(a) * size * 0.4,
        Math.sin(a) * size * 0.4,
        size * 0.35, size * 0.18,
        a, 0, Math.PI * 2
      );
      ctx.fill();
    }
    // Center dot
    ctx.fillStyle = C.gold;
    ctx.beginPath();
    ctx.arc(0, 0, size * 0.2, 0, Math.PI * 2);
    ctx.fill();
    ctx.restore();
  },

  drawBorderLeaf(ctx, x, y, angle, size) {
    ctx.save();
    ctx.translate(x, y);
    ctx.rotate(angle);
    ctx.fillStyle = C.olive;
    ctx.beginPath();
    ctx.moveTo(0, -size);
    ctx.quadraticCurveTo(size * 0.6, 0, 0, size);
    ctx.quadraticCurveTo(-size * 0.6, 0, 0, -size);
    ctx.fill();
    ctx.restore();
  },

  drawGuardStripes(ctx) {
    ctx.strokeStyle = C.nokhodi;
    ctx.lineWidth = 1.5;
    // Between outer and main border
    const outerInner = OUTER_BORDER_W;
    ctx.strokeRect(outerInner - 0.5, TOP - TOTAL_BORDER + outerInner - 0.5,
                   W - 2 * outerInner + 1, BOT - (TOP - TOTAL_BORDER + outerInner) + 1);
    // Between main and inner border
    const mainInner = OUTER_BORDER_W + MAIN_BORDER_W;
    ctx.strokeRect(mainInner - 0.5, TOP - INNER_BORDER_W - 0.5,
                   W - 2 * mainInner + 1, BOT - TOP + INNER_BORDER_W + 1);
    // Outermost edge
    ctx.strokeStyle = C.gold;
    ctx.lineWidth = 1;
    ctx.strokeRect(0.5, TOP - TOTAL_BORDER + 0.5,
                   W - 1, BOT - (TOP - TOTAL_BORDER) - 1);
  },

  drawCorners(ctx) {
    // Corner ornament fills at border intersections
    const corners = [
      { x: OUTER_BORDER_W, y: TOP - TOTAL_BORDER + OUTER_BORDER_W },
      { x: W - OUTER_BORDER_W - MAIN_BORDER_W, y: TOP - TOTAL_BORDER + OUTER_BORDER_W },
    ];
    for (const c of corners) {
      // Small rosette in each corner square
      ctx.save();
      ctx.translate(c.x + MAIN_BORDER_W / 2, c.y + MAIN_BORDER_W / 2);
      rosetta(0, 0, MAIN_BORDER_W * 0.3, 6, C.ajor, C.gold);
      ctx.restore();
    }
  },

  drawOuterMotifs(ctx) {
    // Repeating small geometric triangles along outer border
    const step = 12;
    ctx.fillStyle = C.laki;
    // Top edge
    for (let x = 0; x < W; x += step) {
      ctx.beginPath();
      ctx.moveTo(x + step / 2, TOP - TOTAL_BORDER + 2);
      ctx.lineTo(x + step, TOP - TOTAL_BORDER + OUTER_BORDER_W - 2);
      ctx.lineTo(x, TOP - TOTAL_BORDER + OUTER_BORDER_W - 2);
      ctx.fill();
    }
  },

  drawInnerMotifs(ctx) {
    // Small rosettes along inner border
    const step = 18;
    const iy = TOP - INNER_BORDER_W / 2;
    for (let x = LEFT; x < RIGHT; x += step) {
      rosetta(x, iy, 3, 4, C.nokhodi, C.gold);
    }
  }
};
```



## Integration with Existing Render Pipeline

### Modified `render()` Function

The existing `render()` function currently draws the background inline. The modification replaces inline background drawing with a single `drawImage()` from the pre-rendered buffer:

```javascript
function render(t) {
  ctx.save();
  if (shake > 0) ctx.translate((Math.random() - 0.5) * shake, (Math.random() - 0.5) * shake);

  // *** REPLACED: All inline background drawing ***
  // Single drawImage call from pre-rendered buffer
  ctx.drawImage(BackgroundRenderer.getBuffer(), 0, 0);

  // Fringe and kilim remain dynamic (at edges, outside border system)
  drawFringe(2, 1);
  drawKilim(FRINGE_H);
  drawKilim(BOT);
  drawFringe(BOT + KILIM_H + 4, 1);

  // Gameplay elements (unchanged draw order)
  for (let i = 0; i < lachak.length; i++) drawLachakShape(lachak[i], i);
  for (const f of flowers) if (f.hp > 0) drawFlower(f, t);
  drawToranj(t);
  drawPendant(pendUp, false);
  drawPendant(pendDn, true);
  for (const d of drops) drawBoteh(d, t);
  drawPaddle();
  // ... balls, sparks, combo displays, HUD ...
}
```

### Initialization Hook

Background generation is triggered during `startGame()` and level transitions:

```javascript
function startGame() {
  // ... existing reset logic ...
  if (BackgroundRenderer.needsRegeneration(LevelManager.currentLevel)) {
    BackgroundRenderer.regenerate(LevelManager.currentLevel);
  }
}
```

### Level-Based Variation

Background patterns can vary per level by seeding the random number generator with the level number. The `EslimiGenerator` receives the `levelNum` parameter to produce different vine layouts:

- **Levels 1-2**: Sparser vine patterns, cooler abrash tones
- **Levels 3-4**: Denser patterns, warmer abrash tones
- **Level 5**: Maximum density, richest color palette

The `BackgroundRenderer.needsRegeneration()` method compares the current level to determine if a new buffer is needed.

## Data Models

### VinePoint

```javascript
{ x: number, y: number }
```

### VineElement

```javascript
{
  type: 'leaf' | 'blossom',
  x: number,
  y: number,
  angle: number,        // rotation angle in radians
  size: number,         // radius in pixels
  color: string         // CSS color from palette
}
```

### AbrashBand

```javascript
{
  y: number,            // top Y position
  height: number,       // band height (30-80px)
  hueShift: number,     // ±5-12% from base
  satShift: number      // ±5-12% from base
}
```

### BorderLayout

```javascript
{
  outerWidth: number,   // 8-12px
  mainWidth: number,    // 28-36px
  innerWidth: number,   // 6-10px
  totalWidth: number    // sum of all three
}
```

## Error Handling

- **Canvas Context Failure**: If `getContext('2d')` returns `null` for the offscreen canvas, fall back to inline rendering (current behavior without enhancement).
- **Memory Constraints**: The offscreen buffer (660×920×4 bytes ≈ 2.4MB) is well within browser limits. If `document.createElement('canvas')` fails, log a warning and skip background pre-rendering.
- **Level Out-of-Range**: If an invalid level number is passed to `regenerate()`, clamp to valid range [1, totalLevels].
- **Rendering Timeout**: If pre-rendering takes longer than expected (> 100ms), it still completes synchronously since it occurs only at level load, not per-frame.

## Utility Functions

### Color Conversion Helpers

```javascript
function hexToRGB(hex) {
  const r = parseInt(hex.slice(1, 3), 16);
  const g = parseInt(hex.slice(3, 5), 16);
  const b = parseInt(hex.slice(5, 7), 16);
  return { r, g, b };
}

function rgbToHSL(r, g, b) {
  r /= 255; g /= 255; b /= 255;
  const max = Math.max(r, g, b), min = Math.min(r, g, b);
  let h, s, l = (max + min) / 2;
  if (max === min) { h = s = 0; }
  else {
    const d = max - min;
    s = l > 0.5 ? d / (2 - max - min) : d / (max + min);
    switch (max) {
      case r: h = ((g - b) / d + (g < b ? 6 : 0)) / 6; break;
      case g: h = ((b - r) / d + 2) / 6; break;
      case b: h = ((r - g) / d + 4) / 6; break;
    }
  }
  return { h: h * 360, s, l };
}
```



## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system—essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Knot Cell Dimensions Within Bounds

*For any* generated knot texture grid, every cell SHALL have width in the range [3, 5] pixels and height in the range [2, 4] pixels.

**Validates: Requirements 1.1**

### Property 2: Knot Cell Color Variation Within Range

*For any* pair of adjacent knot cells in a generated texture, the absolute lightness difference between them SHALL be between 3% and 8% of the base lightness value.

**Validates: Requirements 1.2**

### Property 3: Abrash Band Heights Within Range

*For any* valid field height and generated set of abrash bands, every band height SHALL be between 30 and 80 pixels.

**Validates: Requirements 2.1**

### Property 4: Abrash Band Count Within Range

*For any* valid field height, the number of generated abrash bands SHALL be between 4 and 8 inclusive.

**Validates: Requirements 2.3**

### Property 5: Abrash Color Shift Within Range

*For any* generated abrash band color, the hue and saturation shift from the base field color SHALL be within ±5–12% of the base value.

**Validates: Requirements 2.2**

### Property 6: Eslimi Pattern Coverage Density

*For any* generated eslimi filler pattern covering a field area, every 60×60 pixel sub-region within the field SHALL contain at least one decorative element (vine segment, leaf, or blossom).

**Validates: Requirements 3.3**

### Property 7: Eslimi Blossom Petal Count

*For any* generated blossom element in the eslimi filler pattern, the petal count SHALL be at least 5.

**Validates: Requirements 3.2**

### Property 8: Filler Pattern Palette Conformance

*For any* generated filler pattern element, its color SHALL be a variation (within ±15% lightness) of one of the defined carpet palette colors (laki, olive, gold, ajor, sormei).

**Validates: Requirements 3.4**

### Property 9: Border Band Width Constraints

*For any* generated border layout, the Outer_Border width SHALL be in [8, 12] px, the Main_Border width SHALL be in [28, 36] px, and the Inner_Border width SHALL be in [6, 10] px.

**Validates: Requirements 4.1**

### Property 10: Border Vine Reversal Intervals

*For any* generated border vine stem pattern, the distance between consecutive direction reversals SHALL be between 40 and 80 pixels.

**Validates: Requirements 5.1**

### Property 11: Border Vine Element Spacing

*For any* generated border vine pattern, the spacing between consecutive leaf/blossom attachments along the stem SHALL be between 20 and 40 pixels.

**Validates: Requirements 5.2**

### Property 12: Border Blossom Petal Count

*For any* generated border blossom, the petal count SHALL be at least 4 and have a visible center element.

**Validates: Requirements 5.3**

### Property 13: Conditional Background Regeneration

*For any* level transition where the background design does not change between the old and new level, the background buffer SHALL NOT be regenerated.

**Validates: Requirements 7.4**
