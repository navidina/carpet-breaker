# Design Document: Basic Game Features

## Overview

This design adds seven core game features to "گل‌چین" (Golchin — Carpet Breaker), an Iranian-themed Breakout-style game implemented as a single HTML file using Canvas 2D. The features introduce level progression, difficulty scaling, pause functionality, high score persistence, combo scoring with visual feedback, a pause button for touch devices, and a level indicator in the HUD.

**Key constraint:** All code lives in one HTML file. The architecture must extend the existing IIFE-based structure without splitting into multiple files. We introduce logical subsystems as namespaced objects within the single closure.

### Design Principles

1. **Single-file integrity** — No external dependencies or build steps; everything stays in the one HTML file.
2. **State machine driven** — Game states (MENU, READY, PLAY, PAUSED, LEVEL_COMPLETE, OVER, WIN) govern what updates and renders.
3. **Separation of concerns via modules** — Logical subsystems (LevelManager, ScoreSystem, PauseController, StorageManager, HUD) are plain objects with clear APIs, even though they coexist in one closure.
4. **Progressive enhancement** — If localStorage is unavailable, the game still works without persistence.

## Architecture

```mermaid
stateDiagram-v2
    [*] --> MENU
    MENU --> READY : Start Game
    READY --> PLAY : Launch Ball
    PLAY --> PAUSED : Escape / Pause Button
    PAUSED --> PLAY : Resume
    PAUSED --> MENU : Restart (resets to MENU → READY)
    PLAY --> LEVEL_COMPLETE : All flowers destroyed
    LEVEL_COMPLETE --> READY : After 2s, next level loaded
    PLAY --> OVER : Lives = 0
    PLAY --> READY : Ball lost, lives > 0
    LEVEL_COMPLETE --> WIN : No more levels
    OVER --> MENU : Retry
    WIN --> MENU : Play Again
```

### High-Level Module Interaction

```mermaid
graph TD
    GameLoop[Game Loop] --> StateRouter[State Router]
    StateRouter --> |PLAY/READY| PhysicsEngine[Physics Engine]
    StateRouter --> |LEVEL_COMPLETE| LevelManager[Level Manager]
    StateRouter --> |PAUSED| PauseController[Pause Controller]
    
    PhysicsEngine --> ScoreSystem[Score System]
    PhysicsEngine --> LevelManager
    ScoreSystem --> StorageManager[Storage Manager]
    ScoreSystem --> HUD[HUD Renderer]
    LevelManager --> HUD
    PauseController --> HUD
    
    HUD --> Canvas[Canvas 2D]
```

## Components and Interfaces

### 1. State Machine (Extended)

The existing `S` object is extended with two new states:

```javascript
const S = { MENU: 0, READY: 1, PLAY: 2, OVER: 3, WIN: 4, PAUSED: 5, LEVEL_COMPLETE: 6 };
```

The game loop's `update()` function checks `state` and routes to the appropriate handler:
- `S.PLAY` / `S.READY` → physics, input, collision
- `S.PAUSED` → no updates (render only)
- `S.LEVEL_COMPLETE` → countdown timer, then advance level

### 2. LevelManager

Responsible for generating level configurations, tracking current level, and transitioning between levels.

```javascript
const LevelManager = {
  currentLevel: 1,        // 1-indexed
  totalLevels: 5,         // minimum 5
  levelConfigs: [],       // generated on init
  
  // API
  init(),                  // Pre-generate all level configs
  getConfig(levelNum),     // Returns { flowerCount, shahRatio, arrangement, baseSpeed, dropProb }
  buildFlowersForLevel(levelNum),  // Returns flower array for given level
  advanceLevel(),          // Increment level, return true if more levels exist
  reset(),                 // Reset to level 1
  getLevelDisplayString(), // Returns "مرحله ۳" format string
};
```

**Level configuration generation:**

| Level | Min Flowers | Shah-Abbasi Ratio | Arrangement     | Speed Multiplier | Drop Probability |
|-------|-------------|-------------------|-----------------|-----------------|-----------------|
| 1     | ~45         | ~20%              | Grid + toranj gap | 1.0×            | 0.12 (12%)      |
| 2     | ~55         | ~25%              | Offset grid     | 1.08×           | 0.12            |
| 3     | ~60         | ≥40%              | Diamond pattern | 1.16×           | 0.12            |
| 4     | ~65         | ≥50%              | Circular rings  | 1.24×           | 0.084 (70%)     |
| 5     | ~70         | ≥60%              | Dense honeycomb | 1.32×           | 0.084           |

Each level differs from the previous by at least one of: flower count, shah-abbasi proportion, or spatial arrangement pattern.

### 3. ScoreSystem

Handles score calculation, combo tracking, multiplier logic, and high score comparison.

```javascript
const ScoreSystem = {
  combo: 0,
  maxMultiplier: 10,
  
  // API
  onFlowerDestroyed(flower, position),  // Increment combo, calculate score, trigger effects
  onPaddleBounce(),                     // Reset combo to 0
  onBallLost(),                         // Reset combo to 0
  calculatePoints(basePoints),          // Returns basePoints * min(combo, maxMultiplier)
  getCombo(),                           // Returns current combo
  reset(),                              // Reset combo to 0
};
```

**Combo logic:**
- Increments on each flower destruction without paddle contact
- Resets to 0 on paddle bounce or ball loss
- Multiple balls share a single combo counter
- Visual feedback at combo ≥ 3 (floating multiplier near destroyed flower)
- Reward sound at combo = 5 threshold

### 4. PauseController

Manages pause/resume transitions and the pause overlay.

```javascript
const PauseController = {
  savedState: null,   // Snapshot of game state before pause
  
  // API
  pause(),            // Freeze game, store state, show overlay
  resume(),           // Restore state, hide overlay, resume loop
  restart(),          // Reset everything to level 1 initial state
  isPaused(),         // Returns boolean
  handleInput(key),   // Route Escape key
};
```

**State preservation on pause:**
All mutable game state is preserved naturally because the game loop simply stops calling `update()` when `state === S.PAUSED`. No snapshot/restore is needed — the state variables remain in place. On resume, the loop resumes calling `update()` with the existing state.

### 5. StorageManager

Encapsulates localStorage access with graceful fallback.

```javascript
const StorageManager = {
  STORAGE_KEY: 'golchin_highscore',
  
  // API
  getHighScore(),          // Returns number (0 if unavailable/corrupted)
  saveHighScore(score),    // Writes if score > current high score
  isAvailable(),           // Returns boolean
};
```

**Error handling:**
- Wraps all localStorage access in try/catch
- Validates stored value is a non-negative number via `parseFloat` + `isNaN` + `>= 0` check
- Defaults to 0 on any failure
- Never displays errors to the player

### 6. HUD (Extended)

The existing HUD drawing is extended with new elements:

```javascript
const HUD = {
  // New elements
  drawPauseButton(state),        // Renders ⏸ in top-right quadrant (44×44 min)
  drawLevelIndicator(level),     // Renders "مرحله ۳" in top-center
  drawComboMultiplier(combo, x, y, progress),  // Floating ×۳ near flower
  drawLevelAnnouncement(level, progress),      // Centered announcement
  drawHighScore(score),          // On menu screen
  drawNewRecordIndicator(),      // "رکورد جدید!" flash
  
  // Visibility rules
  shouldShowPauseButton(state),  // true for PLAY, READY only
  shouldShowLevelIndicator(state), // true for PLAY, PAUSED only
};
```

**Pause button specifications:**
- Position: top-right quadrant of canvas, offset from edge
- Size: minimum 44×44 CSS pixels (scaled with canvas)
- Contrast: button fill/border differs from background by ≥ 3:1 ratio
- Hidden in MENU, OVER, WIN, PAUSED states

**Level indicator specifications:**
- Position: top-center of border frame
- Format: "مرحله" + Persian numeral (e.g., "مرحله ۳")
- Hidden in MENU, OVER, WIN states

### 7. Persian Numeral Utility

The existing `faDigits()` function serves as the numeral conversion utility. It converts Arabic numerals 0-9 to Persian numerals ۰-۹.

```javascript
// Already exists in the codebase:
const faDigits = n => String(n).replace(/\d/g, d => '۰۱۲۳۴۵۶۷۸۹'[d]);
```

## Data Models

### Level Configuration

```javascript
{
  level: Number,           // 1-indexed level number
  flowerCount: Number,     // Target number of flowers
  shahRatio: Number,       // 0.0-1.0, proportion of shah-abbasi flowers
  arrangement: String,     // 'grid' | 'offset' | 'diamond' | 'rings' | 'honeycomb'
  speedMultiplier: Number, // 1.0 + 0.08 * (level - 1), capped at 1.5
  dropProbability: Number, // Power-up drop chance per flower destruction
}
```

### Game State (Extended)

```javascript
{
  state: Number,            // S.MENU | S.READY | S.PLAY | S.PAUSED | S.LEVEL_COMPLETE | S.OVER | S.WIN
  score: Number,
  lives: Number,
  level: Number,            // Current level (1-indexed)
  combo: Number,            // Current combo counter
  balls: Array,             // Ball objects
  paddle: Object,           // Paddle state including wideT timer
  flowers: Array,           // Current level's flower blocks
  drops: Array,             // Active power-up drops
  sparks: Array,            // Visual particles
  levelCompleteTimer: Number, // Countdown for level-complete state (2000ms)
  levelAnnounceTimer: Number, // Countdown for level announcement (1500ms)
  comboDisplays: Array,     // Active floating combo multiplier animations
}
```

### Combo Display Object

```javascript
{
  x: Number,         // Position near destroyed flower
  y: Number,
  value: Number,     // Multiplier value to display (e.g., 3)
  startTime: Number, // Animation start timestamp
  duration: Number,  // 400-800ms
}
```

### High Score Storage Format

```
Key: "golchin_highscore"
Value: String representation of a non-negative integer (e.g., "1250")
```

## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Ball speed calculation is correct and capped

*For any* level number n ≥ 1, the calculated initial ball speed should equal `baseSpeed * min(1 + 0.08 * (n - 1), 1.5)`, and should never exceed `baseSpeed * 1.5`.

**Validates: Requirements 2.1, 2.4, 2.5**

### Property 2: Level configurations are distinct

*For any* pair of consecutive level configurations (level i, level i+1), at least one of flower count, shah-abbasi ratio, or arrangement pattern must differ between them.

**Validates: Requirements 1.2**

### Property 3: Shah-abbasi ratio meets minimum threshold

*For any* level n ≥ 3, the generated flower layout should have a shah-abbasi ratio of at least `min(0.4 + 0.1 * (n - 3), 0.7)`.

**Validates: Requirements 2.2**

### Property 4: Power-up drop probability reduction

*For any* level n ≥ 4, the power-up drop probability should equal `level1DropProbability * 0.7`.

**Validates: Requirements 2.3**

### Property 5: Persian numeral conversion round-trip

*For any* non-negative integer n, converting n to Persian numerals via `faDigits()` and then back to Arabic should produce the original number.

**Validates: Requirements 1.3, 4.2, 7.1**

### Property 6: Level transition preserves lives and score

*For any* game state transitioning from LEVEL_COMPLETE to a new level, the player's lives and score after transition should equal their values before the transition.

**Validates: Requirements 1.5**

### Property 7: No state mutation during pause

*For any* game state in PAUSED, calling the update function with any input events should leave all game object positions, velocities, timers, and counters unchanged.

**Validates: Requirements 3.5, 3.6**

### Property 8: Pause/resume is a state-preserving round-trip

*For any* game state in PLAY or READY, pausing then immediately resuming should produce a game state identical to the original (ball positions/velocities, paddle position/width, power-up timers, combo counter, score, lives, level).

**Validates: Requirements 3.3**

### Property 9: Restart produces canonical initial state

*For any* game state, triggering restart should produce a state with level=1, score=0, lives=3, combo=0, no active power-up effects, and ball in READY/stuck position.

**Validates: Requirements 3.4**

### Property 10: No state mutation during level-complete

*For any* game state in LEVEL_COMPLETE, paddle movement inputs, ball physics, and launch inputs should not modify game positions or velocities.

**Validates: Requirements 1.6**

### Property 11: High score persistence — max semantics

*For any* current score and previously stored high score, after calling `saveHighScore()`, the stored value should equal `max(currentScore, previousHighScore)`.

**Validates: Requirements 4.1**

### Property 12: Corrupted storage defaults to zero

*For any* non-numeric, negative, or undefined value stored in localStorage under the high score key, `getHighScore()` should return 0.

**Validates: Requirements 4.4**

### Property 13: Combo increments on consecutive destructions

*For any* sequence of n consecutive flower destructions without a paddle bounce or ball loss event in between, the combo counter should equal n.

**Validates: Requirements 5.1**

### Property 14: Combo resets on paddle touch or ball loss

*For any* combo counter value c > 0, after a paddle bounce event or ball loss event, the combo counter should be 0.

**Validates: Requirements 5.4, 5.5**

### Property 15: Score multiplier calculation

*For any* combo counter value c and base point value p, the score earned for a flower destruction should equal `p * min(c, 10)`.

**Validates: Requirements 5.3**

### Property 16: Single shared combo counter with multiple balls

*For any* game state with n > 1 active balls, there should be exactly one combo counter, and any ball destroying a flower should increment the same counter.

**Validates: Requirements 5.7**

### Property 17: HUD element visibility by game state

*For any* game state s, the pause button should be visible if and only if s ∈ {PLAY, READY}, and the level indicator should be visible if and only if s ∈ {PLAY, PAUSED}.

**Validates: Requirements 6.3, 7.1, 7.3**

## Error Handling

| Scenario | Handling |
|----------|----------|
| localStorage unavailable | `StorageManager.isAvailable()` returns false; high score defaults to 0; game operates normally without persistence |
| Corrupted high score value | `getHighScore()` returns 0; no error displayed to player |
| Level config out of bounds | `getConfig()` clamps to valid range [1, totalLevels] |
| Ball speed exceeds cap | Speed is clamped to `baseSpeed * 1.5` in the velocity setter |
| Negative combo | Combo is clamped to 0 minimum (unsigned semantics) |
| AudioContext unavailable | `Sound.ensure()` returns null; all sound functions silently no-op |
| Canvas resize edge cases | `fit()` function recalculates scale; pause button uses CSS pixel measurements |

## Testing Strategy

### Property-Based Tests (fast-check)

Property-based testing is highly applicable to this feature set because:
- Level configuration generation has clear mathematical constraints
- Score/combo calculations are pure functions with well-defined invariants
- State machine transitions have universal properties (preservation, reset)
- The numeral conversion is a pure transformation suitable for round-trip testing

**Framework:** fast-check (JavaScript property-based testing library)

**Configuration:**
- Minimum 100 iterations per property test
- Each test tagged with: `Feature: basic-game-features, Property {number}: {property_text}`

**Properties to implement (17 properties identified above):**
Each correctness property gets a single property-based test with appropriate generators for level numbers, scores, game states, combo values, and storage contents.

### Unit Tests (Example-Based)

Unit tests complement property tests for specific scenarios:
- Victory screen displays on completing all levels (Req 1.4)
- Pause overlay contains Resume and Restart buttons (Req 3.2)
- New high score indicator appears when score exceeds stored value (Req 4.3)
- Combo display position is within 40px of flower position (Req 5.2)
- Reward sound triggers at combo = 5 threshold (Req 5.6)
- Pause button positioned in top-right quadrant with 44×44 minimum size (Req 6.1)
- Pause button click produces same result as Escape key (Req 6.2)
- Level announcement displays for 1.5s at level start (Req 7.2)

### Integration Tests

- Full level playthrough: start → complete all flowers → level transition → next level
- Pause during active power-up timer → resume → timer continues from where it left off
- Multiple balls active → flower destroyed → combo increments → ball lost → combo resets
- Game over → high score saved → restart → high score displays on menu
