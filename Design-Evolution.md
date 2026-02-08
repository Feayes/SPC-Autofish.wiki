This page summarizes how **SPC-Autofish** evolved during development  
and highlights key lessons learned along the way.

It is **not a full development log**.  
Detailed trial-and-error notes and experimental failures are intentionally omitted.

The purpose of this page is to document **design insights** that influenced  
the final architecture.

---

## Early Detection Challenges

Early versions of the bot revealed several issues related to letter detection:

- Inconsistent detection between L and R letters
- Overly permissive matching causing false positives
- Matching scores exceeding expected ranges

These issues led to the realization that detection logic  
needed stricter boundaries and clearer separation of concerns.

As a result, L and R detection were split into independent pipelines  
with separate templates and thresholds.

---

## Click Timing Refinements

Initial click timing relied on loosely controlled delays,  
which resulted in inconsistent real-world behavior.

Through iterative testing, it became clear that:

- Randomized delays reduced predictability
- Processing overhead significantly affected actual timing
- Consistency was more important than variability

The final design prioritizes **deterministic timing**  
with controlled compensation for processing overhead.

---

## Multi-Letter Handling Improvements

Earlier implementations struggled when multiple letters  
appeared simultaneously during a minigame.

Key improvements included:

- Separating detection from click execution
- Explicitly tracking which letter positions were already processed
- Enforcing a strict left → right click order

These changes eliminated missed clicks and duplicate actions,  
especially under fluctuating frame rates.

---

## State Management Lessons

One of the most impactful lessons was the importance of  
explicit state tracking.

Implicit assumptions about minigame transitions led to  
unintended carry-over behavior between sessions.

The final design uses clear state boundaries to:

- Detect minigame start and end reliably
- Reset internal tracking safely
- Avoid residual input between rounds

---

## Simplicity Over Cleverness

Several experimental ideas were intentionally discarded,  
including adaptive thresholds and automatic calibration.

While technically feasible, these approaches introduced:

- Hidden complexity
- Difficult debugging scenarios
- Unpredictable edge cases

The project ultimately favored **simple, explicit, and observable behavior**  
over automation that attempted to infer uncertain state.

---

## Summary

The evolution of SPC-Autofish emphasized:

- Clear separation of responsibilities
- Deterministic behavior over heuristic guessing
- Stability over aggressive optimization

These lessons shaped the final system into a tool  
designed for long-running, predictable automation.
