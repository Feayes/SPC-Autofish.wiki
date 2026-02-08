This page explains how **SPC-Autofish** detects fishing minigame letters   
and decides when and how to perform mouse clicks.

The focus here is on **logic and design decisions**, not on code-level details.

---

## Detection Strategy

SPC-Autofish uses a **template matching approach** to detect the fishing   
minigame letters **L** and **R** on screen.

This strategy was chosen because:

- The letters have a consistent visual appearance
- Detection needs to be fast and predictable
- False positives are more harmful than missed detections
- Deterministic behavior is preferred over probabilistic models

Rather than attempting to “understand” the game state,   
the bot only reacts to what is visually present on screen.

---

## Preprocessing and Matching

Before matching templates, the captured image is preprocessed to improve reliability:

- Contrast is enhanced to make letters stand out from the background
- Minor noise reduction is applied to stabilize detection
- Matching scores are normalized and clamped to a safe range

Detection uses **separate templates and thresholds** for L and R letters.   
This allows fine-tuning each letter independently and avoids bias   
when one letter is visually harder to detect than the other.

---

## Handling Multiple Letters

Fishing minigames may show **multiple letters at once**.

To handle this correctly:

1. All detected letters in a frame are collected
2. Duplicate detections are filtered based on spatial distance
3. Remaining letters are sorted **from left to right**
4. Only one click is performed per processing cycle

This approach ensures that:
- Letters are clicked in the correct order
- Rapid visual changes do not cause spam clicking
- The bot remains stable under varying frame rates

---

## Click Ordering Logic

Clicks are intentionally executed **from left to right**.

This decision was made to:
- Match natural human reaction patterns
- Avoid ambiguous click order when multiple letters appear
- Keep behavior consistent across different minigame layouts

The bot does not attempt to optimize for speed by skipping order;   
correctness is always prioritized over reaction time.

---

## Click Timing and Cooldowns

Every click is subject to a **global cooldown**.

The cooldown system exists to:

- Prevent accidental double clicks
- Avoid overlapping inputs
- Keep timing consistent and human-like

Actual click timing is designed to be stable rather than random.   
Small processing overhead is accounted for to achieve a predictable   
real-world delay between clicks.

---

## State Tracking

SPC-Autofish maintains explicit internal state to track:

- Whether a minigame is currently active
- Which letter positions have already been clicked
- When a minigame has ended

When no letters are detected after an active phase,   
the bot safely resets its state before waiting for the next minigame.

This prevents residual clicks and unintended carry-over between sessions.

---

## Error Avoidance Philosophy

The detection and clicking system is designed with a conservative mindset:

- If confidence is low, the bot does nothing
- If timing is uncertain, clicks are delayed or skipped
- If state is ambiguous, the system resets cleanly

This philosophy reduces edge-case failures and keeps long AFK sessions stable.

---

## Summary

The detection and clicking logic prioritizes:

- Visual certainty over aggressive automation
- Deterministic behavior over adaptive guessing
- Stability over maximum throughput

This makes SPC-Autofish reliable across different environments,   
screen resolutions, and extended runtimes.
