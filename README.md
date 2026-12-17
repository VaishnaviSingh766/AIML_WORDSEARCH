# CSP AI Word Search

A browser-based and desktop word-search game powered by constraint satisfaction. Select a knowledge field, answer clues by finding words in a generated letter grid, and advance through increasingly difficult levels.

## Features

- Constraint Satisfaction Problem (CSP) grid generation using backtracking, MRV-inspired ordering, and forward checking
- Multiple subjects: Computer Science, Space, Geography, Biology, Physics, and History
- Custom topics
- Unlimited question fetching through the Datamuse API
- Offline question bank when the API is unavailable
- Six increasingly difficult levels
- Diamond rewards, hits, streak bonuses, hints, sound effects, and responsive gameplay
- Two user interfaces:
  - A standalone web app (`index.html`)
  - A Tkinter desktop app (`ai_studio_code.py`)

## Getting Started

### Web version

The web version has no build step or package installation.

1. Open `index.html` directly in a modern browser.
2. Select one or more fields, or enter a custom topic.
3. Choose **Start**.
4. Drag across adjacent letters to form a word, then choose **Check**.

An internet connection is recommended for fresh questions. If Datamuse is unavailable, the app uses the built-in offline question bank.

You can also serve the folder locally:

```powershell
python -m http.server 8000
```

Then visit `http://localhost:8000`.

### Desktop version

The desktop version uses Python and the Tkinter standard library.

```powershell
python ai_studio_code.py
```

Tkinter is normally included with standard Python installations on Windows. If the module is unavailable, install a Python distribution that includes Tkinter.

## How to Play

1. Select one or more knowledge fields.
2. Read the clue displayed for each active word.
3. Find the matching uppercase word in the grid.
4. Connect adjacent letters in a valid direction and select **Check**.
5. Complete every clue to advance to the next level.

Each level increases the grid size and available word directions. The grid starts with horizontal and vertical placements and later can use diagonal and reverse directions.

## Hint and Reward System

- Start with five hits.
- Earn diamonds for correct answers.
- An incorrect answer consumes a hit.
- Extra consecutive correct answers increase the streak.
- Free CSP hints are available at the start of a game.
- Additional hints can be purchased with diamonds.

## Project Structure

```text
.
|-- index.html          # Responsive browser game
|-- ai_studio_code.py   # Tkinter desktop game
|-- .gitignore          # Environment and credential exclusions
`-- README.md
```

## Technology

- HTML5, CSS, and vanilla JavaScript
- Python 3 and Tkinter
- Datamuse word and definition API
- CSP backtracking with domain and forward-checking logic
- Web Audio API for browser sound effects
