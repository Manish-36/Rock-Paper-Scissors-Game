# Rock Paper Scissors

An interactive Rock Paper Scissors game built with vanilla HTML, CSS, and JavaScript where you play against a computer opponent with live score tracking and round feedback.

## Preview

<img width="1917" height="867" alt="Screenshot 2026-12-13 162213" src="https://github.com/user-attachments/assets/93649fbc-90a9-4d18-b2fe-9715d22c575c" />

## Features

* **Interactive Move Buttons:** Choose between Rock (`#rock` in red), Paper (`#paper` in blue), and Scissors (`#scissors` in green) using emoji buttons with hover opacity transitions.
* **Randomized Computer Opponent:** Randomly selects `"rock"`, `"paper"`, or `"scissors"` each round using `Math.random()` and `Math.floor()`.
* **Live Scoreboard & Round Results:** Tracks and updates both **Your score** and **Computer score** in real time while displaying round outcomes (`You WIN!`, `You LOSE!`, or `It's a TIE!`).
* **Clean Centered Layout:** Styled over a `#f1f1f1` background with centered typography, flex button alignment, and color-coded score highlights.

---

## Project Structure

```text
├── index.html      # Move buttons, round result text, and score display markup
├── style.css       # Button colors, hover effects, typography, and layout styling
├── index.js        # Computer choice generator, round winner logic, and score updates
└── preview.png     # Application screenshot for the README
