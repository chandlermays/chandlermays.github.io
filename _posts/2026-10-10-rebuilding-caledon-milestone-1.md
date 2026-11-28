---
layout: post
title: "Rebuilding CaledonEngine: Starting Over, Building It Better"
description: "Milestone 1: why I restarted the engine, and replacing hidden singletons with Inversion of Control."
project: Caledon
---

I'm rebuilding my game engine from scratch, and this time, I'm taking the slow road on purpose. It didn't start with some grand architectural vision. It started with a messy branch.

While working on component registration, I caught myself writing branching logic to choose between `xmlCreator` and `defaultCreator`. That was a symptom of a much bigger problem: once CaledonEditor entered development, the original purpose of my Game project had fundamentally changed. The legacy architecture was bending under requirements it was never designed to support.

Rather than keep patching the cracks, I decided to start over and build the foundation properly.

Caledon is a modular C++20 game engine for Windows, organized around clear separation of concerns:

- **CaledonEngine:** a static library containing the engine's core systems
- **CaledonEditor:** the editor workspace and development tools
- **PacMan:** a standalone game executable
- **PacManModule:** a hot-reloadable game DLL

## Milestone 1: Complete

One of my biggest priorities this time around was eliminating the tight coupling that plagued the previous architecture.

I removed hidden singletons entirely. Because the engine is a static library, global state can create separate instances across DLL boundaries, leading to subtle and difficult-to-track issues. Instead, Caledon now follows **Inversion of Control (IoC)**. The host Application explicitly registers the systems it needs, and the engine provides an `EngineContext` for accessing those systems.

No hidden dependencies. No relying on global state. Just explicit ownership and clear boundaries between systems.

**What's implemented so far:**

- Engine lifecycle and frame loop
- Logging subsystem
- SDL3 input subsystem, including event polling, action maps, and quit handling

**What's next:**

- Window and renderer graphics subsystem
- CaledonEditor's ImGui workspace

Milestone 1 is officially pushed to [GitHub](https://github.com/chandlermays/Caledon), and this is just the beginning.

One of the most valuable lessons I've learned from this project is that sometimes the best way forward is to step back, recognize where the architecture went wrong, and be willing to rebuild with a better understanding of the problem.

If you've ever scrapped your own work to build it the way you wish you'd done it from day one, you know the feeling.