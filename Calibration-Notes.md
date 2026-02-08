# Calibration Notes

This page explains why **manual calibration** is required in SPC-Autofish   
and how it fits into the overall system design.

Calibration is not a usage tutorial.   
It documents the **reasoning and constraints** behind calibration decisions.

---

## Why Calibration Is Necessary

SPC-Autofish interacts with the game purely through **screen capture**   
and **mouse input**.

Because of this, the bot cannot rely on:
- Game memory
- Internal coordinates
- Server-side state

All interactions are based on what appears on screen,   
which makes calibration unavoidable.

---

## Screen-Dependent Behavior

Several factors directly affect screen coordinates and detection accuracy:

- Monitor resolution
- Windowed vs fullscreen mode
- UI scale and operating system scaling
- Minecraft GUI settings

Even small differences in these parameters can shift   
the position of on-screen elements by several pixels.

As a result, fixed coordinates cannot be universally correct.

---

## Detection Area Calibration

The fishing minigame appears in a predictable **relative position**,   
but not at a fixed absolute coordinate across all setups.

Calibration ensures that:
- Only the relevant screen region is captured
- Background noise is minimized
- Detection performance remains stable

Over-capturing introduces noise.   
Under-capturing risks missing letters.

---

## Inventory Interaction Calibration

Auto-store relies on interacting with inventory slots   
using predefined screen positions.

This approach assumes:
- A consistent inventory layout
- Stable slot spacing
- No dynamic UI rearrangement

Because these conditions vary between systems,   
slot positions must be calibrated manually once per setup.

---

## Design Choice: Manual Over Automatic

Automatic calibration was intentionally avoided.

Reasons include:
- Reduced complexity
- Predictable behavior
- Easier debugging
- Fewer hidden assumptions

Manual calibration makes system behavior explicit   
and avoids silent failures caused by incorrect guesses.

---

## Stability Over Convenience

Calibration is treated as a **one-time setup cost**   
in exchange for long-term stability.

Once calibrated correctly:
- Detection becomes consistent
- Auto-store actions remain reliable
- Long AFK sessions require minimal supervision

This trade-off aligns with the project's focus   
on deterministic and stable automation.

---

## Summary

Calibration in SPC-Autofish is:

- Required due to screen-based interaction
- A deliberate design choice, not a limitation
- Central to achieving reliable long-term automation

By accepting calibration as part of setup,   
the system remains predictable and maintainable    
across a wide range of environments.
