# MacFox Firefox Theme Rules

## Architecture & Scope
- Custom macOS-inspired Firefox `userChrome.css` / `userContent.css` theme forked from WhiteSur.
- Do NOT read or modify unrelated legacy stylesheets unless explicitly asked. Always locate the exact selector file first using `grep`/`rg`.
- Maintain compatibility with the **Adaptive Tab Bar Colour (ATBC)** extension (avoid hardcoding opaque backgrounds over `--lwt-accent-color` or ATBC theme variables unless scoped).

## Editing & Verification Rules
- Preserve existing WhiteSur CSS custom property names (`--gnome-*`, `--macfox-*`, `--urlbar-*`) and media queries.
- Before finishing any CSS edit, run `git diff` to verify minimal, targeted changes with valid brace matching.
- Never commit or push automatically without explicit approval.