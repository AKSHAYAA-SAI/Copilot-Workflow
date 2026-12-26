# Product Requirement Document: Dark Mode Theme Toggle

## 1. Overview

Add a user-controlled light and dark theme to the memory game. The feature must allow players to switch themes without interrupting an active game, preserve their theme preference across browser sessions, and maintain readable, accessible visuals in both themes.

## 2. Goals

- Give players a clear and convenient way to switch between light and dark themes.
- Preserve the selected theme when the player reloads or revisits the game.
- Apply the selected theme consistently to every visible game surface.
- Preserve current gameplay behavior, progress, scores, and grid selection when the theme changes.
- Meet accessibility expectations for keyboard use, screen readers, and contrast.

## 3. Non-Goals

- Adding custom color palettes beyond light and dark.
- Adding automatic theme changes while the game is open.
- Changing the game rules, card symbols, scoring, or timer behavior.
- Introducing an external theme library or backend service.

## 4. Users and Use Cases

### Primary Users

Players who prefer dark interfaces, play in low-light environments, or need a theme that is more comfortable for their visual needs.

### Key Use Cases

1. A player opens the game for the first time and receives a theme based on their operating system preference.
2. A player switches from light to dark mode using the theme toggle.
3. A player reloads the page and sees their previously selected theme.
4. A player changes the theme during an active game without losing card state, moves, time, or matches.
5. A keyboard-only player can locate, focus, and operate the theme toggle.
6. A screen reader user receives an accurate description of the current theme and toggle action.

## 5. Functional Requirements

### FR-1: Theme Toggle Control

- A theme toggle must be visible in the game header or another consistently visible location.
- The control must provide a clear light/dark theme option.
- The control must have a visible label and an accessible name.
- The control must be operable with a mouse, touch, `Enter`, and `Space`.
- The control must clearly communicate the currently active theme.

### FR-2: Theme Application

- The selected theme must be applied to all visible surfaces, including:
  - Page background and text
  - Header and instructions
  - Statistics panel
  - Grid size controls
  - Game cards and card faces
  - Best scores panel
  - Win modal and modal content
  - Buttons, focus indicators, hover states, and active states
- Theme colors must remain visually distinct and readable.
- The card front and card back must remain visually distinguishable in both themes.
- Theme changes must not alter the layout or card dimensions.

### FR-3: Initial Theme Selection

- On first visit, the game must use the user's operating system color preference:
  - Dark theme when the system preference is dark
  - Light theme when the system preference is light
- If the browser does not expose a usable system preference, the game must default to light theme.
- A previously saved user preference must take precedence over the system preference.

### FR-4: Preference Persistence

- The selected theme must be saved in browser `localStorage`.
- The saved value must be restored on page load.
- If the saved value is missing or invalid, the game must fall back to the initial theme selection described in FR-3.
- Saving or loading a theme preference must not affect existing game scores or game state.

### FR-5: Active Game Preservation

- Switching themes must not:
  - Reset moves, matches, timer, or rating
  - Flip or unflip cards
  - Change the selected grid size
  - Clear the current card selection
  - Clear saved scores
- Theme switching must not restart the timer or alter the active game.

### FR-6: Theme State and Labels

- The toggle's visual state and accessible state must match the active theme.
- The accessible name must describe the action or current state clearly, for example:
  - `Switch to dark theme`
  - `Switch to light theme`
- The control must expose its current state through appropriate accessibility attributes.
- Any icon used in the toggle must include a text label or accessible alternative.

## 6. UX Requirements

- The theme toggle should be compact and visually consistent with existing buttons.
- The control should remain usable at mobile and desktop widths.
- Theme changes should occur immediately without a page reload or animation that obscures content.
- The active theme should be visually obvious without relying only on color.
- Focus and hover states must remain visible in both themes.
- The page should avoid a flash of the wrong theme on initial load where practical.

## 7. Accessibility Requirements

- The toggle must be keyboard accessible and have a visible focus indicator.
- The toggle must have a programmatic accessible name and current state.
- The theme change must be announced to screen readers when appropriate.
- Text and interactive elements must meet WCAG 2.1 AA contrast requirements in both themes.
- Card symbol content and card state must continue to be exposed through existing accessible labels.
- Theme switching must not introduce keyboard traps or alter the existing tab order unexpectedly.

## 8. Technical Constraints

- Implement the feature in the existing self-contained [memory-game.html](memory-game.html) file.
- Use existing HTML, CSS, and JavaScript patterns; no external dependencies are required.
- Use CSS custom properties for theme values where practical.
- Store the theme preference using `localStorage` under a dedicated, version-safe key.
- Apply the theme through a document-level attribute or class, such as `data-theme="dark"`.
- Preserve existing game-state variables and event-handling behavior.

## 9. Data and Storage

### Storage Key

Use a dedicated key such as `memoryGameTheme`.

### Accepted Values

- `light`
- `dark`

### Invalid or Missing Data

- Missing, malformed, or unsupported values must not prevent the game from loading.
- Invalid values must fall back to the system preference or light theme as described in FR-3.

## 10. Acceptance Criteria

1. A visible theme toggle appears on the game page.
2. Selecting the toggle changes the complete UI from light to dark or dark to light.
3. The toggle's label, icon, and accessible state accurately reflect the active theme.
4. The page loads in the system-preferred theme when no saved preference exists.
5. The page loads in the saved theme after a reload.
6. Invalid or missing saved theme data falls back safely.
7. Switching theme during an active game preserves:
   - Moves
   - Timer
   - Rating
   - Matched cards
   - Currently selected cards
   - Grid size
8. The theme toggle is operable with mouse, touch, `Enter`, and `Space`.
9. The toggle has visible keyboard focus and an accessible name.
10. Text, controls, cards, modal content, and focus indicators remain readable in both themes.
11. The existing 4×4 and 6×6 game functionality continues to work after theme switching.
12. Existing best scores remain intact after theme switching and reloads.

## 11. Test Scenarios

### Initial Theme

- Browser system preference is light and no saved theme exists: game loads in light theme.
- Browser system preference is dark and no saved theme exists: game loads in dark theme.
- Browser cannot provide a system preference: game loads in light theme.

### Theme Toggle

- User switches light to dark: all UI surfaces update immediately.
- User switches dark to light: all UI surfaces update immediately.
- User repeatedly toggles: the UI and accessible state remain synchronized.

### Persistence

- User selects dark, reloads, and confirms dark remains selected.
- User selects light, reloads, and confirms light remains selected.
- Saved theme value is invalid: game safely falls back to the expected initial theme.

### Game State Preservation

- User starts a game, flips cards, changes theme, and confirms no game state resets.
- User changes theme while two mismatched cards are temporarily visible and confirms the mismatch behavior completes normally.
- User changes theme after winning and confirms the modal and saved score remain valid.

### Accessibility and Responsive Behavior

- User navigates to the toggle with the keyboard and operates it with `Enter` and `Space`.
- Screen reader announces the toggle's purpose and current state accurately.
- Toggle and UI remain usable at narrow mobile widths and wide desktop widths.

## 12. Success Metrics

- 100% of visible UI surfaces use the selected theme.
- Theme preference persists across reloads in supported browsers.
- Theme switching causes no game state reset or scoring regression.
- No accessibility regressions in keyboard operation or contrast.
- Existing game behavior remains unchanged apart from the added theme control.

## 13. Risks and Mitigations

| Risk | Mitigation |
| --- | --- |
| Theme flash before CSS/JavaScript applies | Apply a saved theme early in page initialization or use a document-level theme attribute before the main UI renders. |
| Invalid `localStorage` data | Validate stored values and fall back safely. |
| Theme change resets game state | Keep theme state separate from game state and only update theme-related DOM attributes/classes. |
| Low contrast in one theme | Define and verify all theme colors against WCAG 2.1 AA contrast requirements. |
| Accessibility state becomes stale | Update the toggle's label, icon, and accessibility attributes together whenever the theme changes. |

## 14. Rollout

- Implement and test the feature in the existing standalone HTML file.
- Verify both themes in supported desktop and mobile browsers.
- Confirm existing gameplay, score persistence, and keyboard behavior remain unchanged.
- Release as a normal update to the memory game.
