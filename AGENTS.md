# AGENTS.md — Imaginary Projects

This repository is a collection of independent imaginary projects by Md. Shourov. Each top-level folder (except `_template/`) is one project.

## Adding a project

- Create one kebab-case folder per project; copy `_template/README.md` into it and fill it in.
- Prefer a self-contained `index.html` for web prototypes: no build step, works offline after load, runs on modest hardware and mobile widths.
- Add the project to the table in the root `README.md`, and add its card to the game-picker home page in the root `index.html` (GitHub Pages serves it at https://shourov735.github.io/imaginary-projects/).
- Projects must not depend on each other or share state.

## Rules

- No secrets, credentials, tokens, or private/personal data anywhere in the repo.
- Fictional worlds and products are the point; do not present invented facts, users, or metrics as real.
- Preserve existing projects when adding new ones; do not rewrite a working prototype unless asked.
- Keep each project's README honest about what is implemented vs. imagined next.

## Language & humour (collection signature)

- **Bangla by default, English one tap away.** Every project — present and future — opens in Bangla (বাংলা) on first load, with a clear বাংলা/English switch on every screen. Switching must never reset game state. Bangla mode uses Bengali numerals and a Hind Siliguri / Noto Sans Bengali font stack. The full game is translated (UI, story, hints, toasts, endings), not just headings.
- **Humour is the differentiator.** Anyone can generate a game with AI; what makes this collection different is the wit. Every project carries genuinely funny titles, subtitles, descriptions and small touches (loading lines, toasts, empty states, endings) in **both** languages — warm, Dhaka-flavoured humour that makes a visitor smile, never mocking the player.
- Picker cards and README rows follow the same rule: Bangla first, funny in both languages.
- **Back to the picker.** Every project carries a visible "← সব পাগলামি · All games" pill linking to `../` (the picker home page), fixed on screen without covering HUD or the language switch. Exception: `island-zero/` (compiled export, never modify) — its players use the browser back button until a new export.
- Exception: `island-zero/` is a compiled Godot Web export pushed by the owner — never modify it. Its picker card is bilingual; in-game language changes require a new export from the private source repo.
