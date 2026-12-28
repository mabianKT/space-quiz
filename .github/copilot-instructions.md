# Copilot instructions

## Project structure and running

- The app is a single, self-contained `index.html`; its markup, styles, quiz data, and behavior all live in that file.
- Open `index.html` directly in a browser to run it. There are no configured build, test, or lint commands.

## App conventions

- Keep quiz content in the `questions` array. Each question's `correct` value is a zero-based index into its `answers` array.
- Quiz flow is controlled by `questionIndex`, `score`, and `answered`; `renderQuestion`, `selectAnswer`, and `showResults` update the UI for each state.
- Keep answer choices as native buttons and preserve focus movement between question, feedback/next action, and results.
- Preserve the existing accessibility and display preferences: live feedback, visible keyboard focus, `prefers-color-scheme` theme variables, and `prefers-reduced-motion` handling for animations.
- Keep CSS and JavaScript inline in `index.html`; do not introduce a framework, server, or dependency without a project requirement.
