---
layout: post
title: "Caledon Milestone 3: Runtime Game Modules"
description: "Loading game code from a DLL at runtime, with a C-ABI contract and string-based component registration."
project: Caledon
---

<!-- Video: upload your clip to assets/videos/ and uncomment:
<video controls muted playsinline style="width:100%"><source src="{{ site.baseurl }}/assets/videos/FILE.mp4" type="video/mp4"></video>
-->

For this milestone, I tackled one of the most exciting architectural challenges in custom engine development: runtime game module loading and dynamic component registration.

To make my engine truly generic and lay the groundwork for upcoming tooling, I couldn't rely on hard-coding game-specific logic or linking game code directly into the core executable.

## What I built to bridge the gap

- **RAII DynamicLibrary wrapper:** a robust cross-platform utility to safely load and unload dynamic libraries (.dll) and resolve exported symbol addresses.
- **ModuleSubsystem and C-ABI contract:** a clean engine subsystem that enforces deterministic teardown ordering, ensuring game scenes and components are fully destroyed before the module unloads.
- **String-based ComponentRegistry:** replaced rigid compile-time dependencies with an instance-based factory system. Game modules (`PacmanModule`) register components like `MovementComponent` and `PacmanController` by name, allowing the engine and future editor panels to instantiate them dynamically.

To put this architecture to the test, I built an input-driven Pac-Man showcase where game-side controllers and movement components respond fluidly to input maps across the DLL boundary!

## Next up for Milestone 4

Building out the Physics Subsystem! Before diving into editor UI work, I'll be porting over a 2D physics architecture (*RigidBody2D, BoxCollider2D, CircleCollider2D, and collision event handling*) to give entities physical presence, handle walls and triggers, and replace basic movement with proper velocities and collision detection.