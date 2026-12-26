# Product Requirement Document: Snake & Ladder Game

## 1. Overview

Create a self-contained, browser-based Snake & Ladder game for two local players. The game will use a 10×10 board, a six-sided dice, fixed ladders and snakes, and standard turn-based rules. It must work without external libraries or a backend.

## 2. Goals

- Provide a complete, playable local two-player game.
- Make turns, player positions, dice results, and movement outcomes easy to understand.
- Support desktop, tablet, and mobile layouts.
- Preserve keyboard, screen reader, and reduced-motion accessibility.
- Keep the implementation in a single standalone HTML file.

## 3. Non-Goals

- Online multiplayer or matchmaking.
- AI opponents.
- User accounts, server persistence, or backend services.
- Configurable board layouts or custom rules.
- Animated character movement across the board.

## 4. Users and Use Cases

### Primary Users

- Friends or family sharing one device.
- Players learning the rules of Snake & Ladder.
- Users who need keyboard and screen reader support.

### Key Use Cases

1. Two players open the game and take turns rolling the dice.
2. A player lands on a ladder and climbs to the destination.
3. A player lands on a snake and slides to the destination.
4. A player rolls a six and receives another turn.
5. A player rolls too high near square 100 and must wait for an exact roll.
6. A player reaches square 100 and wins.
7. A player starts a new game after a win or at any point during play.

## 5. Functional Requirements

### FR-1: Board

- Display 100 squares numbered 1 through 100.
- Arrange the board in a serpentine pattern, with 100 at the top-left and 1 at the bottom-left.
- Clearly identify every ladder and snake start and destination.
- Display player markers on the current square.

### FR-2: Players and Turns

- Support exactly two local players.
- Begin with Player 1.
- After a completed turn, switch to the other player.
- Show the active player's name and each player's current position.
- Prevent dice rolls after the game has ended.

### FR-3: Dice

- Generate a random integer from 1 through 6.
- Update the visible dice and an accessible dice-result announcement.
- Roll only when the user activates the Roll dice control.

### FR-4: Movement

- Move the active player by the rolled number.
- If the target is greater than 100, leave the player on the current square.
- If the target is 100, declare the active player the winner.
- Apply a ladder or snake immediately when the player lands on its start square.
- If a player rolls six, allow another turn after a completed move.
- A player who rolls six and cannot make an exact move does not receive another turn.

### FR-5: Fixed Jumps

The initial board uses:

| Type | Start | Destination |
| --- | ---: | ---: |
| Ladder | 4 | 25 |
| Ladder | 13 | 46 |
| Ladder | 33 | 49 |
| Ladder | 42 | 63 |
| Ladder | 50 | 69 |
| Ladder | 62 | 81 |
| Ladder | 74 | 92 |
| Snake | 99 | 78 |
| Snake | 95 | 75 |
| Snake | 92 | 88 |
| Snake | 89 | 68 |
| Snake | 76 | 58 |
| Snake | 66 | 45 |
| Snake | 54 | 31 |
| Snake | 40 | 3 |

### FR-6: Game Reset

- Provide a New game control.
- Reset both positions to 0.
- Restore Player 1 as the active player.
- Reset the dice to 1.
- Clear the previous game outcome and enable dice rolling.

### FR-7: Status Feedback

- Announce dice rolls and movement outcomes.
- Explain exact-roll failures near square 100.
- Explain ladder climbs and snake slides.
- Announce wins and the active player's turn.

## 6. UX Requirements

- Keep the board and control panel visible at desktop widths.
- Stack the controls above the board at narrow widths.
- Use distinct marker colors and labels for both players.
- Keep controls large enough for touch use.
- Use clear, concise status text without relying only on color.
- Avoid movement animation so gameplay remains predictable and accessible.

## 7. Accessibility Requirements

- Use semantic HTML and an accessible page title.
- Provide a visible keyboard focus indicator.
- Make the Roll dice and New game controls operable with keyboard and touch.
- Expose board squares as grid cells with numeric labels.
- Provide a screen reader announcement for dice results and status updates.
- Preserve readable text and control contrast.
- Avoid relying on color alone to identify ladders, snakes, or players.
- Respect `prefers-reduced-motion`; the game does not require motion.

## 8. Technical Constraints

- Implement in a single `snake-and-ladder.html` file.
- Use HTML, CSS, and JavaScript only.
- Do not use external libraries, web fonts, APIs, or backend services.
- Use browser-native DOM APIs and `Math.random()`.
- Keep game state in memory only.

## 9. Data and State

The game state consists of:

- `positions`: `[player1Position, player2Position]`
- `currentPlayer`: 0 or 1
- `gameOver`: boolean
- Fixed `ladders` and `snakes` mappings

No persisted data is required.

## 10. Acceptance Criteria

1. A 10×10 board with squares 1–100 is visible.
2. Player 1 starts at 0 and Player 2 starts at 0.
3. Rolling produces a value from 1–6 and updates the visible dice.
4. The active player's marker moves by the rolled amount.
5. Turns switch after a completed move unless the player rolled six.
6. A six grants another turn after a valid move.
7. A ladder climb and snake slide use the fixed mappings.
8. A roll exceeding 100 leaves the player on the current square and switches turns.
9. Reaching 100 ends the game and disables dice rolling.
10. New game resets positions, turn, dice, status, and game outcome.
11. The board and controls remain usable at desktop and mobile widths.
12. The controls are keyboard accessible and status updates are announced.

## 11. Test Scenarios

### Basic Turn

- Start a new game.
- Roll the dice.
- Confirm the result is 1–6.
- Confirm Player 1 moves by the result.
- Confirm Player 2 becomes active.

### Six Rule

- Position Player 1 at 10 and force a six.
- Confirm Player 1 moves to 16 and remains active.
- Confirm the next player receives the turn after a later non-six roll.

### Ladders and Snakes

- Position a player on 3 and roll 1 to land on 4.
- Confirm the player climbs to 25.
- Position a player on 98 and roll 1 to land on 99.
- Confirm the player slides to 78.

### Exact Roll

- Position a player on 98.
- Force a roll of 3.
- Confirm the player stays at 98 and the turn switches.

### Winning

- Position a player on 96.
- Force a roll of 4.
- Confirm the player reaches 100.
- Confirm the game displays a win and disables rolling.

### Reset

- Play until a player moves.
- Activate New game.
- Confirm both positions return to 0, Player 1 starts, and the dice resets.

### Accessibility and Responsive Behavior

- Navigate to controls using only the keyboard.
- Activate Roll dice and New game with Enter or Space.
- Confirm focus indicators remain visible.
- Confirm status and dice result announcements are available.
- Confirm the layout remains usable at narrow mobile widths.

## 12. Success Metrics

- 100% of required rules are demonstrated by acceptance tests.
- The game can be completed from a fresh state without reload or external dependencies.
- No JavaScript errors occur during normal play or reset.
- Controls remain operable with keyboard and touch.
- The board remains readable at the narrowest supported mobile width.

## 13. Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Random dice testing is nondeterministic | Test via controlled random-number stubbing or targeted state checks. |
| Board numbering becomes confusing | Build the board in explicit serpentine rows and verify 1–100 ordering. |
| Player markers overlap on a shared square | Render both markers in one compact marker group. |
| Small mobile cells become unreadable | Use responsive typography and a full-width board. |
| Status updates are missed by assistive technology | Use `role="status"` and `aria-live="polite"` for outcomes. |

## 14. Rollout

- Implement the standalone HTML file.
- Verify all rule and reset scenarios in a supported browser.
- Validate HTML structure and JavaScript syntax.
- Confirm keyboard and mobile behavior.
- Release as a normal update to the project.
