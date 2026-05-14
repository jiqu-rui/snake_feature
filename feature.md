# Snake Game - New Feature Requirements

## 1. Score Persistence
- Save the player's highest score to `localStorage` so it persists across browser sessions.
- Display the high score on the game over screen alongside the current score.

## 2. Difficulty Levels
- Add three difficulty levels: Easy, Medium, Hard.
- **Easy**: snake moves slower, walls are passable (snake wraps around).
- **Medium**: current default behavior.
- **Hard**: snake moves faster, obstacles appear randomly on the board.
- Show a difficulty selector on the start screen.

## 3. Mobile Touch Support
- Add swipe gesture detection for touch devices.
- Support swipe up/down/left/right to change snake direction.
- Add on-screen directional buttons as an alternative input method.

## 4. Pause / Resume
- Press `P` or `Space` to pause and resume the game.
- Show a "Paused" overlay when the game is paused.

## 5. Sound Effects
- Play sound effects for: eat food, game over, level up.
- Add a mute/unmute toggle button.

## 6. Snake Skin Customization
- Allow the player to choose from 3 different snake color themes.
- Persist the selected theme to `localStorage`.
