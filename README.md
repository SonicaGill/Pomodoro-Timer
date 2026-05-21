# Pomodoro Timer

A single-file Pomodoro timer built with vanilla HTML, CSS, and JavaScript.

## How to run

No build step needed. Just open the file:

```bash
# Option 1 – open directly in your browser
open index.html         # macOS
start index.html        # Windows
xdg-open index.html     # Linux

# Option 2 – serve locally (avoids any browser file:// quirks)
npx serve .             # Node.js required
# then visit http://localhost:3000
```

That's it — no npm install, no bundler, no dependencies beyond a browser.

## Features

- 25-min focus / 5-min break (both configurable)
- SVG progress ring that drains in real time
- Gold colour in focus mode → teal in break mode
- Audible two-tone chime when a phase ends
- Auto-transitions from focus → break → focus
- Start / Pause / Resume / Reset
- Spacebar shortcut to start or pause; R to reset
- Daily session history saved in localStorage (resets at midnight)
- Fully responsive — works at 360 px and 1440 px
