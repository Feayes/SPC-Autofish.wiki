This page describes the design and behavior of the **Auto-Store System**
in SPC-Autofish.

The auto-store feature is responsible for periodically moving  
fishing results into a PlayerVault to prevent inventory overflow  
during long AFK sessions.

This page focuses on **design intent and system flow**, not usage instructions.

---

## Purpose

The Auto-Store System exists to solve a simple but critical problem:

- Long fishing sessions quickly fill the player inventory
- Manual inventory management interrupts AFK operation
- Full inventories can cause item loss or halt automation

The goal is to allow SPC-Autofish to run unattended for extended periods
without requiring user interaction.

---

## Trigger Strategy

Auto-store is **not** time-based.

Instead, it is triggered after a defined number of completed minigames.

This design was chosen because:

- Minigame completion is a reliable indicator of progress
- Time-based triggers can vary due to lag or server conditions
- Counting minigames keeps behavior consistent across environments

Once the configured threshold is reached, the system initiates a store cycle.

---

## High-Level Flow

When the auto-store trigger condition is met, the following steps occur:

1. Wait for the current minigame to fully finish
2. Open the in-game chat interface
3. Execute the PlayerVault command
4. Wait for the inventory interface to become available
5. Transfer items using controlled shift-click actions
6. Close the inventory interface
7. Resume normal fishing operation

Each step is separated by small delays to ensure reliability.

---

## Slot-Based Interaction Model

The Auto-Store System uses a **slot-based model** rather than item detection.

Key design decisions:

- Slots are interacted with using fixed screen coordinates
- No attempt is made to identify item types visually
- Actions are deterministic and repeatable

This approach avoids:
- False detections caused by textures or shaders
- Complex image recognition logic
- Unexpected behavior across different resource packs

---

## Safety and Timing Considerations

Several safeguards are built into the auto-store process:

- Auto-store never runs while a minigame is active
- Click timing is throttled to avoid rapid input bursts
- The system pauses briefly before and after inventory interaction

If any step fails visually or temporally, the system resumes fishing
rather than attempting recovery actions.

---

## Design Trade-offs

The Auto-Store System intentionally accepts certain limitations:

- Manual calibration is required for slot positions
- The system assumes a stable screen resolution
- Only a fixed number of slots are handled per cycle

These trade-offs were accepted to keep the implementation simple,
predictable, and easy to debug.

---

## Summary

The Auto-Store System is designed to be:

- Deterministic rather than adaptive
- Reliable rather than clever
- Safe to run over long AFK sessions

By keeping inventory management simple and explicit,   
SPC-Autofish avoids many edge cases that would otherwise   
reduce stability.
