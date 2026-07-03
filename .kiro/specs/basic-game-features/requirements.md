# Requirements Document

## Introduction

This document defines the requirements for adding basic game features to "گل‌چین" (Golchin - Carpet Breaker), an Iranian-themed Breakout-style game. The game currently has core mechanics (paddle, ball, blocks, power-ups, lives, score) but lacks several standard game features that improve replayability, player engagement, and overall polish. These features include a level progression system, pause functionality, high score persistence, difficulty scaling, a visual combo system, and a settings/controls overlay.

## Glossary

- **Game_Engine**: The main game loop and state management system within the single HTML file
- **Level_Manager**: The subsystem responsible for generating and transitioning between levels
- **Score_System**: The subsystem handling score calculation, combo multipliers, and high score persistence
- **Pause_Controller**: The subsystem that handles pausing and resuming gameplay
- **HUD**: The heads-up display showing score, lives, level number, and combo information during gameplay
- **Settings_Panel**: The overlay UI for adjusting game settings (sound, controls info)
- **Storage_Manager**: The subsystem that reads and writes persistent data to localStorage

## Requirements

### Requirement 1: Level Progression System

**User Story:** As a player, I want to progress through multiple levels with different flower layouts, so that the game has more variety and replayability.

#### Acceptance Criteria

1. WHEN all flowers in the current level are destroyed, THE Level_Manager SHALL freeze game input for 2 seconds while displaying a level completion message, and then load the next level.
2. THE Level_Manager SHALL support a minimum of 5 distinct levels, where each level differs from the previous by at least one of: flower count, proportion of shah-abbasi to khatai flowers, or spatial arrangement pattern.
3. WHEN a new level begins, THE HUD SHALL display the current level number in Persian numerals.
4. WHEN the player completes all available levels, THE Game_Engine SHALL display a victory screen showing the total score achieved across all levels.
5. WHEN a new level begins, THE Level_Manager SHALL reset the ball to the paddle in the READY state (requiring player input to launch) while preserving the player's current lives and score.
6. WHILE the level completion message is displayed, THE Game_Engine SHALL not process paddle movement, ball physics, or player launch input.

### Requirement 2: Difficulty Progression

**User Story:** As a player, I want the game to become progressively more challenging, so that I feel a sense of accomplishment as I advance.

#### Acceptance Criteria

1. WHEN a new level begins, THE Game_Engine SHALL set the initial ball speed to the base speed plus 8 percent of the base speed for each level beyond the first, up to the maximum ball speed cap defined in criterion 4.
2. WHILE the player is on level 3 or higher, THE Level_Manager SHALL generate layouts where at least 40 percent of flower blocks are shah-abbasi flowers (two-hit blocks), increasing by 10 percentage points per level beyond level 3 up to a maximum of 70 percent.
3. WHILE the player is on level 4 or higher, THE Level_Manager SHALL reduce the probability of boteh-jegheh (power-up) drops per flower destruction by 30 percent relative to the level 1 drop probability.
4. THE Game_Engine SHALL cap the maximum ball speed at 150 percent of the base speed regardless of level.
5. IF the calculated initial ball speed for a level exceeds 150 percent of the base speed, THEN THE Game_Engine SHALL set the initial ball speed to 150 percent of the base speed.

### Requirement 3: Pause Functionality

**User Story:** As a player, I want to pause and resume the game at any time during gameplay, so that I can take breaks without losing progress.

#### Acceptance Criteria

1. WHEN the player presses the Escape key or taps the pause button while the game is in PLAY or READY state, THE Pause_Controller SHALL immediately freeze all game updates and display a pause overlay within the same animation frame.
2. WHILE the game is paused, THE Pause_Controller SHALL display a "ادامه" (Resume) button and a "شروع مجدد" (Restart) button on the pause overlay.
3. WHEN the player clicks the Resume button or presses Escape while paused, THE Pause_Controller SHALL resume gameplay preserving all game state including ball positions and velocities, paddle position and width, active power-up drop positions, power-up duration timers, combo counter, score, lives, and current level.
4. WHEN the player clicks the Restart button while paused, THE Game_Engine SHALL reset the game to level 1 with score set to 0, lives set to 3, combo counter set to 0, and all power-up effects cleared.
5. WHILE the game is paused, THE Game_Engine SHALL not update ball positions, ball velocities, paddle position, power-up drop positions, power-up duration timers, or any other time-dependent game state.
6. WHILE the game is paused, THE Pause_Controller SHALL ignore paddle movement inputs from mouse, touch, and keyboard so that the paddle position remains unchanged.

### Requirement 4: High Score Persistence

**User Story:** As a player, I want my highest score to be saved between sessions, so that I can try to beat my personal best.

#### Acceptance Criteria

1. WHEN a game ends (game over or victory), THE Storage_Manager SHALL compare the current score to the stored high score and update localStorage if the current score is strictly greater; IF no high score is stored, THEN THE Storage_Manager SHALL treat the stored value as zero for comparison purposes.
2. WHILE the game is in the MENU state, THE HUD SHALL display the persisted high score in Persian numerals (e.g., "بهترین: ۱۲۵۰") on the start screen; IF no high score has been stored, THEN THE HUD SHALL display zero as the high score.
3. WHEN a new high score is achieved, THE Score_System SHALL display a "رکورد جدید!" (New Record!) visual indicator on the game-over or victory screen for a minimum of 2 seconds.
4. IF localStorage is unavailable or the stored high score value is corrupted (non-numeric or negative), THEN THE Storage_Manager SHALL default the high score to zero, continue operating without persistence, and shall not display errors to the player.

### Requirement 5: Combo Scoring System with Visual Feedback

**User Story:** As a player, I want to see visual feedback when I chain hits together, so that I feel rewarded for skillful play.

#### Acceptance Criteria

1. WHEN the player destroys a flower without the ball having touched the paddle since the previous flower destruction, THE Score_System SHALL increment the combo counter by 1.
2. WHILE the combo counter is 3 or higher, THE HUD SHALL display the current combo multiplier value (e.g., "×۳") within 40 pixels of the destroyed flower's position, with a scaling animation lasting between 400 and 800 milliseconds.
3. THE Score_System SHALL multiply the base points earned for each flower destruction by the current combo counter value, up to a maximum multiplier of 10.
4. WHEN the ball touches the paddle, THE Score_System SHALL reset the combo counter to zero.
5. IF a ball is lost (falls below the play area), THEN THE Score_System SHALL reset the combo counter to zero.
6. WHEN the combo counter transitions from below 5 to 5 or higher, THE Game_Engine SHALL play a reward sound effect that is audibly different from the standard flower destruction sound.
7. IF multiple balls are active simultaneously, THEN THE Score_System SHALL maintain a single shared combo counter that increments on any flower destruction regardless of which ball caused it.

### Requirement 6: Pause Button in HUD

**User Story:** As a player on a touch device, I want a visible pause button on screen, so that I can pause without needing a keyboard.

#### Acceptance Criteria

1. WHILE the game is in the PLAY or READY state, THE HUD SHALL display a pause button (⏸) within the top-right quadrant of the game canvas, with a minimum tap target size of 44×44 CSS pixels.
2. WHEN the player taps or clicks the pause button, THE Pause_Controller SHALL pause the game identically to pressing Escape as defined in Requirement 3.
3. WHILE the game is in the MENU, OVER, WIN, or PAUSED state, THE HUD SHALL hide the pause button.
4. THE HUD SHALL render the pause button with sufficient contrast against the game canvas background such that the button border or fill color differs from the underlying background by a contrast ratio of at least 3:1.

### Requirement 7: Level Indicator in HUD

**User Story:** As a player, I want to always see which level I am on, so that I know my progress through the game.

#### Acceptance Criteria

1. WHILE the game is in the PLAYING or PAUSED state, THE HUD SHALL display the current level number in Persian numerals (e.g., "مرحله ۳") in the top-center area of the border frame.
2. WHEN a new level begins (including level 1 at game start), THE Game_Engine SHALL display a level announcement (e.g., "مرحله ۱") centered on the screen for 1.5 seconds before gameplay input is accepted.
3. WHILE the game is in the MENU, OVER, or WIN state, THE HUD SHALL hide the level indicator.
