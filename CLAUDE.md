# Imposter word game: project rules

- A pass-the-phone imposter word game, hosted on GitHub Pages from the repo root. One static `index.html`, vanilla JS, no build step. Keep it that way unless the user asks otherwise.
- The full spec and history are in the handoff docs (`01_PRODUCT_SPEC.md`, `02_HOW_IT_WAS_BUILT.md`, `05_HISTORY_AND_BACKLOG.md`). If they were copied into `docs/`, read them before changing behavior.
- Must keep:
  - The imposter's reveal card looks identical to a crew card. Never a different color.
  - Starting-player weighting: crew weight 1, imposter weight = slider/100 (default 0.5).
  - Scoring: got away +2; caught and guessed +1; crew +1 per imposter caught.
  - Words don't repeat until a category runs out.
  - localStorage keys `imp.players`, `imp.settings`, `imp.scores`, `imp.used`.
  - All user text goes through `esc()` before innerHTML.
  - No alert/confirm/prompt dialogs.
- Removed on purpose, don't re-add: the "Free first word" option, the "Mexican food" category, the red imposter card.
- Categories: 50 broad, not-niche words each, except Anime (20). Every word has a short hint.
- When you explain things to the user, use plain, natural language (no em dashes), and say exactly what to click in GitHub when they need to do something.
