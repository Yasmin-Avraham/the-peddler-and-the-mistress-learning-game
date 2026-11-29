# The Peddler and the Mistress — Learning Game

**Escape from Heleni's Forest** is an interactive Hebrew (RTL) classroom board game based on S.Y. Agnon's classic short story *"The Lady and the Peddler"*.

Designed for 11th-grade Special Education students preparing for the Israeli Literature Bagrut exam, the game is built for full-screen classroom projection with teacher-led facilitation.

Link: https://yasmin-avraham.github.io/the-peddler-and-the-mistress-learning-game/

---

## Features

- **Interactive Forest Trail Map (RTL):** An atmospheric night-forest SVG map with 5 story stations (0 to 4 points to win) moving right-to-left:
  1. **Exposition, Barn & Tool Shed** – Station 1 (Start, 0 pts)
  2. **The Feast & Comforts** – Station 2 (+1 pt)
  3. **The Turning Point (Dreams)** – Station 3 (+2 pts)
  4. **Shema Prayer & Salvation** – Station 4 (+3 pts)
  5. **Victory – Escaped to Freedom!** – Station 5 (+4 pts)
- **Two-Team Race:** Two teams (Team A and Team B) compete along the trail with animated hopping tokens, progress bars, and turn indicators.
- **2 Calm Difficulty Levels (18 Questions Total):**
  - 🟢 **Basic – Sheet Retrieval (+1 point):** 9 direct recall questions from the story and summary sheet (`easy`).
  - 🔵 **Bagrut Challenge – Motifs & Meaning (+2 points):** 9 Bagrut-style questions covering motifs, symbols, the recurring *return/courtship* root motif, and allegory (`bagrut`).
- **Built-in Learning Scaffolds:** Every question card includes a toggleable **Hint** (guiding students where to look on their summary sheet) and a toggleable **Full Teacher Answer**.
- **Teacher Control Panel:**
  - Rename both teams on the fly.
  - Manually adjust team points (`+1` / `-1`).
  - Pick any specific question directly by topic or reset the question bank.
  - Start a new game at any time.
- **Synthesized Audio & Celebration:** Built-in Web Audio API sound effects (with a mute toggle) and a Canvas confetti victory screen when a team reaches Station 5 (4 points).
- **Zero Build Setup:** Pure HTML, CSS, and vanilla JavaScript — runs directly in any modern browser.

---

## Getting Started

No installation or build tools are required.

1. Clone or download this repository.
2. Open `index.html` directly in any modern web browser (Chrome, Edge, Firefox, Safari).
   - *Optional:* Serve locally with any static server, e.g. `npx serve .` or `python -m http.server`.
3. Press `F11` in your browser for full-screen classroom projection.

> **Note:** An internet connection is only needed to load the `Heebo` and `Frank Ruhl Libre` fonts from Google Fonts; the game gracefully falls back to system fonts offline.

---

## Keyboard Shortcuts

While a question card is open (the letter shortcuts also work when the keyboard is set to the Hebrew layout):

| Key | Action |
| --- | --- |
| `H` | Toggle Hint |
| `A` | Toggle Full Teacher Answer |
| `Esc` | Close modal and return question to the bank |

---

## Project Structure

```text
.
├── index.html      # Main RTL page structure, SVG forest backdrop, and modals
├── styles.css      # Dark-forest & gold high-contrast theme and animations
├── questions.js    # Station definitions, difficulty config, and 18-question bank
├── app.js          # Game engine, Bezier trail geometry, Web Audio SFX, confetti
├── README.md       # Project documentation
└── .gitignore      # Git ignore rules
```

---

## Customizing Questions

To edit or add questions, modify the `questionsBank` object (`easy`, `bagrut`) in `questions.js`. Each question object follows this structure:

```js
{
  topic: "נושא השאלה",
  question: "נוסח השאלה?",
  answer: "התשובה המלאה למורה.",
  hint: "רמז – היכן לחפש בדף הסיכום."
}
```
