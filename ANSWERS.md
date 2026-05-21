# ANSWERS.md

## 1. How to run

Open `index.html` directly in any modern browser — no install needed.

If you prefer a local server:
```bash
npx serve .
```
Then visit `http://localhost:3000`.

---

## 2. Stack & design choices

**Stack:** Vanilla HTML/CSS/JS — one file, zero dependencies.  
I chose this because the task is a single self-contained UI with no routing, no shared state across pages, and no build pipeline required. A framework would add complexity without benefit here.

**Visual decision 1 — the SVG progress ring takes up ~60 % of the viewport width.**  
The ring is the primary at-a-glance signal for "how much time is left." Sizing it to `min(300px, 78vw)` means it's large enough to read without looking at the numbers on both a phone and a laptop. A small indicator bar would force the user to read the countdown every time; the ring lets them glance and understand instantly.

**Visual decision 2 — the accent colour switches from gold (focus) to teal (break).**  
The whole colour theme (ring stroke, countdown number, ambient glow, button background) flips via a single CSS class on `<body>`. Rather than relying on a label alone, the colour gives an immediate, peripheral signal of which phase you're in — useful if the app is in a corner of your screen and you glance at it.

---

## 3. Responsive & accessibility

**Responsive behaviour:**  
On a 360 px phone the ring scales to `78vw`, the font sizes use `clamp()` so they shrink gracefully, the buttons wrap to two rows, and the settings stack tightly with reduced gap. On a 1440 px laptop everything is centred with `max-width` constraints so it doesn't stretch uncomfortably wide.

**Accessibility handled — keyboard navigation:**  
Spacebar starts or pauses the timer; R resets it. All interactive elements are reachable by Tab and show a visible `:focus-visible` outline in the accent colour. The timer's `<div>` carries `role="timer"` and `aria-live="polite"` so screen readers can announce the countdown. Buttons have `aria-label` attributes so their state is clear even when the label text changes (e.g. "Resume").

**Accessibility skipped — reduced-motion:**  
I did not add a `prefers-reduced-motion` media query to disable the ring animation and done-flash pulse. Users with vestibular disorders who have that preference set would still see the animations. With another day I would wrap all transitions and keyframe animations in `@media (prefers-reduced-motion: no-preference)`.

---

## 4. AI usage

I used Claude (claude.ai) during this project.

**What I asked:** "Build a Pomodoro timer as a single HTML file — vanilla JS, SVG ring, history in localStorage, audible beep using Web Audio API."

**What it gave me:** A working first draft with the ring math, the tick loop, and localStorage logic all functional.

**What I changed and why:**  
The AI used a fixed `setInterval` without accounting for the tab being backgrounded. Browsers throttle `setInterval` in hidden tabs (to ~1 s minimum, sometimes worse), which means the countdown can drift. I changed the tick logic to record `Date.now()` at start and recalculate `remaining` as `totalSecs - Math.floor((Date.now() - startedAt) / 1000)` on each tick — so the display always reflects real wall-clock time even if the interval fires late. The AI draft would have lost seconds on any tab switch.

I also replaced the AI's inline `style="color: …"` colour overrides with a single `--accent` CSS variable and a `body.break-mode` class, which made the theme switch a one-liner rather than touching six separate elements.

---

## 5. Honest gap

The settings inputs (focus and break duration) can only be changed while the timer is stopped. If you're mid-session and realise you want a 20-minute focus block instead of 25, you have to reset first — losing your current countdown.

**What I'd do with another day:**  
Add an "apply on next phase" button that queues the new duration without interrupting the current countdown. The new value would take effect when the phase naturally ends and the timer auto-transitions. This would require storing a `pendingFocusMins` / `pendingBreakMins` variable separate from the active `totalSecs`, and applying it inside `onPhaseEnd()` before starting the next interval.
