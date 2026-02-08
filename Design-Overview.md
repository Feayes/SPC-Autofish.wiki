This page provides a high-level overview of how **SPC-Autofish** is designed   
and how its main components work together.

This is **not a usage guide** and does not cover configuration details.   
It focuses on design decisions and overall system flow.

---

## Background

This project started as a personal automation experiment   
in a multiplayer Minecraft environment that uses an   
input-based fishing minigame (L / R prompts).

The goal was to enable stable AFK fishing while exploring    
computer vision detection and input automation techniques.

The project name reflects its original testing context   
and does not imply server-specific behavior.

---

## Project Goals

SPC-Autofish was designed with the following goals in mind:

- Reliable detection of fishing minigame letters (L / R)
- Consistent and human-like input timing
- Minimal false clicks and double actions
- Ability to run for long AFK sessions without manual intervention
- Simple configuration without complex setup steps

---

## High-Level Flow

At a high level, the bot operates in a continuous loop:

1. Capture a specific region of the screen where the fishing minigame appears
2. Detect visible L / R letters using template matching
3. Sort detected letters from left to right
4. Perform the corresponding mouse clicks with controlled timing
5. Detect when the minigame ends and reset internal state
6. Trigger auxiliary systems such as auto re-cast or auto-store when needed

This loop is designed to be lightweight and predictable, prioritizing stability   
over aggressive optimization.

---

## Core Components

The system is conceptually divided into several components:

- **Screen Capture**
  - Responsible for grabbing the relevant screen area
  - Tuned to minimize noise and unnecessary processing

- **Detection Engine**
  - Uses template matching with preprocessing
  - Applies separate thresholds for L and R letters

- **Click Controller**
  - Enforces left → right click order
  - Applies global cooldowns to prevent double clicks

- **State Management**
  - Tracks active minigame state
  - Resets safely between minigame sessions

- **Automation Features**
  - Auto re-cast when inactivity is detected
  - Auto-store inventory after a defined number of minigames

Each component is intentionally kept simple to reduce unexpected behavior.

---

## Design Philosophy

Several principles guided the implementation:

- **Deterministic behavior over randomness**
- **Explicit state tracking instead of heuristics**
- **Readable logic over clever tricks**
- **Fail-safe behavior when uncertain**

The goal is not to maximize speed, but to achieve reliable and repeatable results   
across different environments and long runtimes.

---

## Scope and Limitations

SPC-Autofish intentionally does **not**:

- Attempt to bypass server-side protections
- Adapt dynamically using machine learning
- Interact with unrelated game systems

These limitations are deliberate to keep the project maintainable and predictable.

Further technical details are documented in other wiki pages.
