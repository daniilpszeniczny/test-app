# quiz-cli

An interactive command-line quiz game for learning JavaScript (and related topics). Lightweight ES module CLI that runs in Node.js and uses a simple JSON file of categorized questions.

---

## Project overview

quiz-cli is a small interactive terminal quiz application that:
- Presents categorized multiple-choice quizzes (e.g., JavaScript Basics, Node.js Fundamentals, General Programming).
- Shuffles questions and tracks progress and score.
- Provides per-question feedback and explanations.
- Shows final results and a summary of incorrect answers.
- Offers a replay option.

Use cases:
- Quick self-assessment for developers learning JavaScript and Node.js fundamentals.
- Demo or learning tool to demonstrate a simple Node.js CLI app using ES modules, readline, and ANSI colors.

---

## Tech stack

- Node.js (ES modules; package.json: "type": "module")
- Native Node APIs used:
  - fs/promises (read questions JSON)
  - readline (interactive CLI)
  - url/path utilities (file path resolution)
- ANSI terminal styling implemented in src/colors.js

Minimum Node version: >= 18.0.0 (as specified in package.json engines)

---

## Installation / Setup

Requirements
- Node.js (v18+)

Steps
1. Clone the repository (or download the source).
2. From the project root, install dependencies (if you plan to add packages; this repo uses only Node core APIs, but running the npm scripts is standard):

   npm install

Note: The project is implemented using only Node core modules in the provided files, so there are no external runtime dependencies listed in package.json.

---

## How to run

Start the quiz from the project root:

- Using npm script:
  npm start

- Or directly with Node:
  node index.js

index.js includes a shebang (#!/usr/bin/env node) and is the CLI entrypoint. The app uses ES modules (package.json has "type": "module").

---

## Usage

When you run the CLI you will be guided through an interactive session:

1. A colored banner is displayed (index.js → showBanner()).
2. The app loads questions from data/questions.json.
3. You select a category (e.g., "JavaScript Basics", "Node.js Fundamentals", "General Programming").
4. You choose how many questions to answer (options depend on availability — e.g., All, 3, 5).
5. Each question is presented with numbered choices. Use the prompt to enter a selection.
6. After each answer you receive immediate feedback (correct/incorrect) and an explanation (if provided).
7. A progress bar and percentage are shown while progressing through questions.
8. At the end the app shows:
   - Final score and percentage
   - Performance message
   - A list of incorrect answers that shows your answer vs the correct one
9. You are offered to retry (confirm prompt). Press Enter prompts are used where applicable.

Helpers in src/input.js provide:
- createInterface() — readline interface
- prompt(), select(), confirm(), pressEnter() — promise-based user interactions

---

## File structure

Top-level
- index.js
  - CLI entrypoint. Loads questions, controls flow, handles errors and replay loop.
- package.json
  - Project metadata and scripts (start, test). Declares "type": "module" and engine Node >= 18.
- data/questions.json
  - The quiz data source. Contains a top-level `categories` object. Each category contains a name and an array of questions (see format below).

src/
- src/colors.js
  - ANSI color and styling helpers (colorize, red, green, bold, etc.) used to style banner, feedback, and errors.
- src/input.js
  - Readline-based input helpers: createInterface, prompt, select, confirm, pressEnter.
- src/quiz.js
  - Quiz class with core logic:
    - Shuffles questions (Fisher–Yates).
    - Tracks currentIndex, score, answers.
    - askQuestion(rl) – presents question, captures selection, gives feedback and explanation.
    - renderProgressBar() – textual progress bar.
    - showResults() – prints final summary and incorrect answers.

data/
- data/questions.json
  - Contains three categories in the provided data:
    - "javascript": name "JavaScript Basics" — 5 questions
    - "nodejs": name "Node.js Fundamentals" — 5 questions
    - "general": name "General Programming" — 5 questions
  - Question entry format (example):
    {
      "question": "What keyword is used to declare a constant in JavaScript?",
      "options": ["var", "let", "const", "define"],
      "answer": 2,                // index of correct option (0-based)
      "explanation": "The 'const' keyword declares a block-scoped constant that cannot be reassigned."
    }

---

## Features

- Category selection with readable category names.
- Question count selection (e.g., All / 3 / 5 depending on availability).
- Shuffled question order on each run.
- Per-question feedback with explanations.
- Progress bar with percentage.
- Results summary with incorrect answer breakdown.
- ANSI colored output for a friendly CLI experience.
- Promise-based input helpers for clean async flow.

---

## Configuration

There are no environment variables or external configuration files required by the code in the repository.

Important notes from the implementation:
- The app expects data/questions.json to exist and follow the categories -> array-of-questions shape shown above.
- index.js uses native Node path utilities (fileURLToPath, dirname) to locate data relative to the script.

---

## Tests

package.json includes a `test` script:
- "test": "node --test"

Running tests:
- npm test

Note: The repository as provided does not include test files. Running `npm test` will run Node's built-in test runner; if no tests are present, it will likely complete with no tests run.

---

## Contributing

Contributions are welcome. Suggested guidelines:
- Add or update questions in data/questions.json. Keep the same question object shape (question, options array, answer index, optional explanation).
- If adding features, keep CLI behavior consistent and preserve async input helpers in src/input.js.
- Consider adding unit tests for Quiz logic (src/quiz.js) and input helper behaviors.

Suggested workflow:
1. Fork the repository.
2. Create a feature branch.
3. Make changes and add tests.
4. Open a pull request with a description of changes.

---

## License

MIT (as specified in package.json)

---

## Additional details & implementation notes

- The project is implemented as ES modules (package.json "type": "module"), so use Node v18+ to run it reliably.
- index.js includes a shebang (`#!/usr/bin/env node`) so it can be made directly executable on Unix-like systems.
- The CLI is built using Node core libraries only (no external dependencies used in the provided files).
- Color helpers in src/colors.js centralize ANSI escape codes and make it easy to change styling.

---

## TODO / Improvements

Based on the current codebase and feature set, possible improvements include:
- Add automated unit tests for Quiz class behavior (scoring, progress, answer recording).
- Add CI configuration (GitHub Actions) to run tests and linting.
- Add support for loading custom question files via CLI flags.
- Persist scores or create a leaderboard.
- Add timers or per-question time limits.
- Add internationalization/localization support for question content and prompts.
- Add more question categories and richer question types (e.g., multiple-correct, free-text).
- Provide packaging for global npm install (add bin entry in package.json) so the CLI can be installed globally.

---

If you want, I can:
- Suggest concrete JSON schema validation for data/questions.json.
- Draft an example question to add.
- Create unit tests for src/quiz.js or input utilities.