# CadenceLock (Lite) — Keystroke Rhythm Authenticator

Biometric-style keystroke dynamics authenticator built strictly in **vanilla HTML, CSS, and JavaScript** using the High Resolution Time API (`performance.now()`), with zero external libraries.

**Live Demo:** https://tejasyadav963-boop.github.io/cadence-lock/

## Features
- **Enrollment Mode:** Records a custom passphrase across 3 consecutive repetitions to compute an average inter-key latency profile saved in `localStorage`.
- **Unlock / Verification Mode:** Compares live typing cadence against the saved profile with an adjustable tolerance threshold slider.
- **Live Visual Cadence Bar:** Displays expected (blue) vs. actual (green/red) inter-key timing intervals for every character pair in real time.
- **Strict Input Hygiene:** Blocks copy-paste/drop, ignores held-key auto-repeats (`e.repeat`) and modifier keys (`Shift`, `Ctrl`, `Alt`), and cleanly pops timestamps on `Backspace`.

## README Questions

### Question 1: Keeping timestamps synced with 5 letters, 2 Backspaces, and holding Shift
Inside `attachHygieneHandlers()`, the `keydown` listener guards against non-character and repeated events:
1. `if (e.repeat) return;` ignores auto-repeat events if you hold down `Shift` or any key.
2. `if (e.key === "Backspace")` pops the last timestamp off the buffer (`buf.pop()`), so hitting Backspace twice removes the last 2 timestamps and keeps the remaining 3 timestamps aligned 1:1 with the 3 letters left in the input.
3. `if (e.key.length === 1)` ensures only single printable characters push `performance.now()` to the buffer—modifier keys like `Shift` (`e.key === "Shift"`, length 5) are never recorded.

### Question 2: Exact score for expected `200ms` vs. actual `300ms` & what the tolerance slider changes
In `scorePair(expectedMs, actualMs)`:
```js
const denom = Math.max(expectedMs, actualMs, 1);
const diff = Math.abs(actualMs - expectedMs);
return Math.max(0, Math.round((1 - diff / denom) * 100));
