# Implementation Plan: Basic Game Features

## Overview

This plan implements seven core features for the Golchin (Carpet Breaker) game — all within the existing single HTML file. The approach is incremental: first extend the state machine and core infrastructure (LevelManager, StorageManager), then layer on gameplay systems (ScoreSystem, PauseController), and finally update the HUD. Property-based tests use fast-check embedded via CDN `<script>` tag within the HTML file's test section.

## Tasks

- [x] 1. Extend state machine and add module scaffolding
  - [x] 1.1 Extend the state object and game loop router
    - Add `PAUSED: 5` and `LEVEL_COMPLETE: 6` to the existing `S` object
    - Add `level`, `combo`, `levelCompleteTimer`, `levelAnnounceTimer`, and `comboDisplays` to game state variables
    - Update the `update()` function to route based on new states (skip physics for PAUSED, run countdown for LEVEL_COMPLETE)
    - _Requirements: 1.1, 1.6, 3.5_

  - [x] 1.2 Create module object stubs
    - Add empty `LevelManager`, `ScoreSystem`, `PauseController`, `StorageManager` object literals with documented API signatures
    - Place them after existing variable declarations but before the game loop
    - _Requirements: 1.2, 3.1, 4.1, 5.1_

- [x] 2. Implement LevelManager and difficulty progression
  - [x] 2.1 Implement LevelManager.init() and getConfig()
    - Generate 5 level configurations with the specified flower counts, shah-abbasi ratios, arrangements, speed multipliers, and drop probabilities from the design table
    - Implement speed multiplier formula: `1.0 + 0.08 * (level - 1)` capped at 1.5
    - Implement shah-abbasi ratio: ≥40% at level 3, +10pp per level, capped at 70%
    - Implement drop probability: reduce by 30% for levels ≥ 4
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5_

  - [x] 2.2 Implement LevelManager.buildFlowersForLevel()
    - Create flower generation logic for each arrangement type (grid, offset, diamond, rings, honeycomb)
    - Use shah-abbasi ratio from level config to assign flower types
    - Ensure each level differs from the previous by at least one parameter
    - _Requirements: 1.2, 2.2_

  - [x] 2.3 Implement level transition logic
    - Detect when all flowers are destroyed → set state to `S.LEVEL_COMPLETE`, start 2-second timer
    - After timer expires, call `LevelManager.advanceLevel()` and load next level's flowers
    - Reset ball to paddle (READY state), preserve lives and score
    - If no more levels, transition to `S.WIN`
    - _Requirements: 1.1, 1.4, 1.5, 1.6_

  - [ ]* 2.4 Write property test: Ball speed calculation is correct and capped (Property 1)
    - **Property 1: Ball speed calculation is correct and capped**
    - For any level n ≥ 1, verify speed = baseSpeed × min(1 + 0.08×(n-1), 1.5) and never exceeds baseSpeed × 1.5
    - **Validates: Requirements 2.1, 2.4, 2.5**

  - [ ]* 2.5 Write property test: Level configurations are distinct (Property 2)
    - **Property 2: Level configurations are distinct**
    - For any pair of consecutive levels, at least one of flower count, shah-abbasi ratio, or arrangement differs
    - **Validates: Requirements 1.2**

  - [ ]* 2.6 Write property test: Shah-abbasi ratio meets minimum (Property 3)
    - **Property 3: Shah-abbasi ratio meets minimum threshold**
    - For any level n ≥ 3, shah-abbasi ratio ≥ min(0.4 + 0.1×(n-3), 0.7)
    - **Validates: Requirements 2.2**

  - [ ]* 2.7 Write property test: Power-up drop probability reduction (Property 4)
    - **Property 4: Power-up drop probability reduction**
    - For any level n ≥ 4, drop probability = level1DropProbability × 0.7
    - **Validates: Requirements 2.3**

- [x] 3. Checkpoint - Ensure level system works
  - Ensure all tests pass, ask the user if questions arise.

- [x] 4. Implement StorageManager and high score persistence
  - [x] 4.1 Implement StorageManager module
    - Implement `isAvailable()` with try/catch around localStorage test write
    - Implement `getHighScore()` with validation (parseFloat, isNaN check, ≥0 check), default to 0
    - Implement `saveHighScore(score)` that writes only if score > current stored high score
    - Use storage key `'golchin_highscore'`
    - _Requirements: 4.1, 4.2, 4.4_

  - [x] 4.2 Integrate high score save on game end
    - Call `StorageManager.saveHighScore(score)` when transitioning to OVER or WIN state
    - Track whether current score exceeded previous high score for "new record" indicator
    - _Requirements: 4.1, 4.3_

  - [ ]* 4.3 Write property test: High score max semantics (Property 11)
    - **Property 11: High score persistence — max semantics**
    - For any current score and stored high score, after saveHighScore(), stored value = max(current, previous)
    - **Validates: Requirements 4.1**

  - [ ]* 4.4 Write property test: Corrupted storage defaults to zero (Property 12)
    - **Property 12: Corrupted storage defaults to zero**
    - For any non-numeric, negative, or undefined stored value, getHighScore() returns 0
    - **Validates: Requirements 4.4**

- [x] 5. Implement ScoreSystem and combo mechanics
  - [x] 5.1 Implement ScoreSystem module
    - Implement `onFlowerDestroyed()`: increment combo, calculate points as basePoints × min(combo, 10)
    - Implement `onPaddleBounce()` and `onBallLost()`: reset combo to 0
    - Single shared combo counter for multiple balls
    - _Requirements: 5.1, 5.3, 5.4, 5.5, 5.7_

  - [x] 5.2 Integrate combo into collision and scoring logic
    - Hook `ScoreSystem.onFlowerDestroyed()` into existing flower collision handler
    - Hook `ScoreSystem.onPaddleBounce()` into existing paddle bounce handler
    - Hook `ScoreSystem.onBallLost()` into existing ball loss handler
    - Replace direct score addition with combo-multiplied score
    - _Requirements: 5.1, 5.3, 5.4, 5.5_

  - [x] 5.3 Implement combo visual feedback
    - Create floating multiplier display (×۳) near destroyed flower when combo ≥ 3
    - Animation: scale-in over 400-800ms, within 40px of flower position
    - Add comboDisplays array, update/render in game loop
    - _Requirements: 5.2_

  - [x] 5.4 Implement reward sound at combo threshold
    - Play distinct reward sound when combo transitions from below 5 to ≥ 5
    - Use existing `Sound` utility for audio playback
    - _Requirements: 5.6_

  - [ ]* 5.5 Write property test: Combo increments on consecutive destructions (Property 13)
    - **Property 13: Combo increments on consecutive destructions**
    - For any sequence of n destructions without paddle bounce/ball loss, combo = n
    - **Validates: Requirements 5.1**

  - [ ]* 5.6 Write property test: Combo resets on paddle touch or ball loss (Property 14)
    - **Property 14: Combo resets on paddle touch or ball loss**
    - For any combo c > 0, after paddle bounce or ball loss event, combo = 0
    - **Validates: Requirements 5.4, 5.5**

  - [ ]* 5.7 Write property test: Score multiplier calculation (Property 15)
    - **Property 15: Score multiplier calculation**
    - For any combo c and base points p, score earned = p × min(c, 10)
    - **Validates: Requirements 5.3**

  - [ ]* 5.8 Write property test: Single shared combo counter (Property 16)
    - **Property 16: Single shared combo counter with multiple balls**
    - For n > 1 active balls, exactly one combo counter; any ball destroying a flower increments it
    - **Validates: Requirements 5.7**

- [x] 6. Checkpoint - Ensure scoring and storage work
  - Ensure all tests pass, ask the user if questions arise.

- [x] 7. Implement PauseController
  - [x] 7.1 Implement PauseController module
    - Implement `pause()`: set state to S.PAUSED (game loop naturally stops updating physics)
    - Implement `resume()`: restore state to S.PLAY or S.READY as appropriate
    - Implement `restart()`: reset to level 1, score 0, lives 3, combo 0, clear power-ups, set state to MENU→READY
    - Implement `handleInput(key)`: toggle pause on Escape key
    - _Requirements: 3.1, 3.3, 3.4, 3.5, 3.6_

  - [x] 7.2 Implement pause overlay rendering
    - Draw semi-transparent overlay when state === S.PAUSED
    - Render "ادامه" (Resume) and "شروع مجدد" (Restart) buttons
    - Wire click/tap handlers for both buttons
    - _Requirements: 3.2_

  - [x] 7.3 Integrate pause into input handling
    - Add Escape key listener that calls PauseController.handleInput()
    - Block paddle movement inputs (mouse, touch, keyboard) when state === S.PAUSED
    - _Requirements: 3.1, 3.6_

  - [ ]* 7.4 Write property test: No state mutation during pause (Property 7)
    - **Property 7: No state mutation during pause**
    - For any PAUSED state, calling update() leaves all positions, velocities, timers, counters unchanged
    - **Validates: Requirements 3.5, 3.6**

  - [ ]* 7.5 Write property test: Pause/resume round-trip (Property 8)
    - **Property 8: Pause/resume is a state-preserving round-trip**
    - For any PLAY/READY state, pause then resume produces identical state
    - **Validates: Requirements 3.3**

  - [ ]* 7.6 Write property test: Restart produces canonical initial state (Property 9)
    - **Property 9: Restart produces canonical initial state**
    - For any game state, restart → level=1, score=0, lives=3, combo=0, no power-ups, ball stuck
    - **Validates: Requirements 3.4**

- [x] 8. Implement HUD extensions
  - [x] 8.1 Implement pause button in HUD
    - Draw ⏸ icon in top-right quadrant with 44×44 minimum tap target
    - Ensure ≥ 3:1 contrast ratio against canvas background
    - Only visible in PLAY and READY states; hidden in MENU, OVER, WIN, PAUSED
    - Wire tap/click on pause button area to PauseController.pause()
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [x] 8.2 Implement level indicator in HUD
    - Display "مرحله ۳" (using faDigits) in top-center of border frame
    - Only visible in PLAY and PAUSED states; hidden in MENU, OVER, WIN
    - _Requirements: 7.1, 7.3_

  - [x] 8.3 Implement level announcement overlay
    - Display centered level announcement (e.g., "مرحله ۱") for 1.5 seconds at level start
    - Block gameplay input during announcement using levelAnnounceTimer
    - _Requirements: 7.2_

  - [x] 8.4 Implement high score display on menu and new record indicator
    - Show "بهترین: ۱۲۵۰" (in Persian numerals) on MENU screen using StorageManager.getHighScore()
    - Show "رکورد جدید!" flash on OVER/WIN screen when new high score achieved, visible for ≥2 seconds
    - _Requirements: 4.2, 4.3_

  - [ ]* 8.5 Write property test: Persian numeral round-trip (Property 5)
    - **Property 5: Persian numeral conversion round-trip**
    - For any non-negative integer n, faDigits(n) converted back to Arabic = original n
    - **Validates: Requirements 1.3, 4.2, 7.1**

  - [ ]* 8.6 Write property test: HUD element visibility by state (Property 17)
    - **Property 17: HUD element visibility by game state**
    - Pause button visible iff state ∈ {PLAY, READY}; level indicator visible iff state ∈ {PLAY, PAUSED}
    - **Validates: Requirements 6.3, 7.1, 7.3**

- [x] 9. Implement level-complete state behavior
  - [x] 9.1 Implement LEVEL_COMPLETE state input blocking
    - During LEVEL_COMPLETE, ignore paddle movement, ball physics, and launch inputs
    - Only decrement levelCompleteTimer; transition to next level when timer expires
    - _Requirements: 1.1, 1.6_

  - [ ]* 9.2 Write property test: No state mutation during level-complete (Property 10)
    - **Property 10: No state mutation during level-complete**
    - For any LEVEL_COMPLETE state, movement/physics/launch inputs do not modify positions or velocities
    - **Validates: Requirements 1.6**

  - [ ]* 9.3 Write property test: Level transition preserves lives and score (Property 6)
    - **Property 6: Level transition preserves lives and score**
    - For any transition from LEVEL_COMPLETE to new level, lives and score remain unchanged
    - **Validates: Requirements 1.5**

- [x] 10. Final wiring and integration
  - [x] 10.1 Wire all modules into the existing game loop
    - Connect LevelManager to game start (init levels, build first layout)
    - Connect ScoreSystem to existing collision handlers
    - Connect PauseController to input event listeners
    - Connect StorageManager to game-over and win transitions
    - Ensure HUD extensions render in the correct draw order
    - _Requirements: 1.1, 1.2, 2.1, 3.1, 4.1, 5.1, 6.1, 7.1_

  - [x] 10.2 Update game reset logic for full feature integration
    - Ensure "Play Again" from WIN state resets all modules (LevelManager.reset(), ScoreSystem.reset(), combo displays cleared)
    - Ensure "Retry" from OVER state resets all modules
    - _Requirements: 1.5, 3.4_

- [x] 11. Final checkpoint - Ensure all tests pass
  - Ensure all tests pass, ask the user if questions arise.

## Notes

- Tasks marked with `*` are optional and can be skipped for faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties from the design document
- Unit tests validate specific examples and edge cases
- All implementation is within the single HTML file — no external dependencies or build steps
- fast-check can be loaded via CDN `<script>` tag for property-based testing
- The existing `faDigits()` function is reused for all Persian numeral display

## Task Dependency Graph

```json
{
  "waves": [
    { "id": 0, "tasks": ["1.1", "1.2"] },
    { "id": 1, "tasks": ["2.1", "4.1"] },
    { "id": 2, "tasks": ["2.2", "2.3", "4.2", "5.1"] },
    { "id": 3, "tasks": ["2.4", "2.5", "2.6", "2.7", "4.3", "4.4", "5.2"] },
    { "id": 4, "tasks": ["5.3", "5.4", "5.5", "5.6", "5.7", "5.8", "7.1"] },
    { "id": 5, "tasks": ["7.2", "7.3", "7.4", "7.5", "7.6"] },
    { "id": 6, "tasks": ["8.1", "8.2", "8.3", "8.4", "9.1"] },
    { "id": 7, "tasks": ["8.5", "8.6", "9.2", "9.3"] },
    { "id": 8, "tasks": ["10.1", "10.2"] }
  ]
}
```
