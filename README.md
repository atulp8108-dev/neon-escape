# Neon Escape

A lightweight, three-lane endless arcade game for mobile and desktop browsers. Dodge neon barriers, collect coins and beat your high score.

## Play

Open `index.html` in a modern browser. No installation, account, network calls or external assets required. To host on GitHub Pages, select Settings → Pages → Deploy from a branch → `main` / `(root)`.

## Controls

- Desktop: left/right arrows or A/D; P or Escape to pause.
- Mobile: on-screen arrows or swipe left/right.
- Optional sound toggle; sound is off by default.

Each cleared obstacle row earns 10 points and each coin earns 5. Speed and difficulty increase over time. Your best completed score is stored locally if browser storage is available. The game pauses when you switch away from the tab.

## Development

The entire game is in `index.html` (HTML, CSS and JavaScript). The simulation uses a separate `createGame` function with injectable randomness for testing. Contributions and reproducible bug reports are welcome.

## License

MIT — see [LICENSE](LICENSE).
