# Nokia 3310 Snake

A skeuomorphic, browser-based recreation of the classic **Snake** game on a Nokia 3310-style phone. Built with plain HTML, CSS, and JavaScript—no frameworks, no build step.

## Features

- **Classic Snake gameplay** on a 20×16 grid with increasing speed as you score
- **Nokia 3310 look & feel** with a skeuomorphic phone body, LCD-style green screen, pixel grid overlay, and physical-style keypad
- **Keyboard and on-screen controls** (click/tap the phone buttons)
- **Score & high score** (high score saved in `localStorage`)
- **Sound effects** via the Web Audio API (piezo-style beeps), with mute toggle
- **Pause / resume** and quick restart
- **Responsive scaling** so the phone fits smaller screens

## Controls

| Action | Keyboard | On-screen |
|---|---|---|
| Move up | `↑` / `W` / `8` | `▲` or `8` |
| Move down | `↓` / `S` / `2` | `▼` or `2` |
| Move left | `←` / `A` / `4` | `4` |
| Move right | `→` / `D` / `6` | `6` |
| Start / restart | `5` / `Enter` / `Space` / `MENU` | `5` or `MENU` |
| Pause / resume | `C` / `Esc` | `C` |
| Mute / unmute | `#` | `#` |

## Run locally

No install required. Just open `index.html` in a browser:

```bash
# clone
git clone https://github.com/luncityainea/nokia-3310-snake.git
cd nokia-3310-snake

# open (any of these)
xdg-open index.html   # Linux
open index.html       # macOS
start index.html      # Windows
```

Or serve it with any static file server.

## Project structure

```
.
├── index.html   # Markup (phone layout and canvas)
├── style.css    # Skeuomorphic Nokia 3310 styling
└── script.js    # Game logic, rendering, input, and audio
```

## Notes

- Audio starts after the first user interaction (browser autoplay policy).
- High score and mute preference are stored locally in your browser.

## License

MIT
