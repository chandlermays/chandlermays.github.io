---
layout: post
title: "Caledon Milestone 2: Rendering"
description: "A singleton-free subsystem architecture and a pass-based rendering pipeline."
project: Caledon
image: assets/images/caledon-milestone-2-rendering.jpg
---

<!-- Video: upload your clip to assets/videos/ and uncomment:
<video controls muted playsinline style="width:100%"><source src="{{ site.baseurl }}/assets/videos/FILE.mp4" type="video/mp4"></video>
-->

Lately, I've been hard at work refactoring and evolving my custom C++20 game engine, Caledon, moving away from global singletons toward a clean, decoupled subsystem architecture.

With Milestone 2 officially wrapped up, I'm excited to share that the rendering pipeline is fully operational!

## What's new under the hood

- **Singleton-free subsystems:** the engine now relies on explicit dependency injection via an `EngineContext`, keeping subsystems like `RenderingSubsystem`, `WindowSubsystem`, and `SceneSubsystem` completely modular and testable.
- **Pure data components:** `SpriteComponent` is now stripped of platform dependencies, acting purely as a data container holding sprite assets, colors, and layers.
- **Centralized pass-based rendering:** the `RenderingSubsystem` queries the active scene, caches drawables, stably sorts them by layer, and executes clean render passes through platform abstractions (`SDLRenderer`).

Next up, Milestone 3: loading the PacMan module dynamically and moving that yellow circle with the keyboard.