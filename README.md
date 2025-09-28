## Dice Game

A simple two-player dice game built with vanilla JavaScript, HTML, and CSS. This is the completed, polished version of the project from the “Complete JavaScript Course” I learned.

### How to Play
- Players take turns rolling a single die.
- Each roll (2–6) adds to the current round score.
- Rolling a 1 loses the round score and passes the turn to the other player.
- Click "Hold" to add the round score to your total, then pass the turn.
- First player to reach 100 points wins.

### Controls
- Roll Dice: Roll the die and accumulate round points.
- Hold: Bank the current round points into your total and switch players.
- New Game: Reset all scores and start over.

### Project Structure
- `index.html`: Markup and game layout
- `style.css`: Styling and animations
- `script.js`: Game logic and interactivity
- `dice-*.png`: Dice face images used by the UI

### Customization
- Target score: In `script.js`, change the winning score (default is 100).
- Styling: Tweak colors, fonts, and layout in `style.css`.
- Rules: Adjust logic in `script.js` (e.g., add a second die, penalties, or a custom hold threshold).

### Known Behaviors
- Rolling a 1 immediately switches the active player and clears the current round score.
- New Game resets scores, active player, and UI state.

