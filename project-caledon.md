---
layout: post
title: Caledon Engine
description: A custom 2D game engine in C++20
image: assets/images/cpp-icon.jpg
nav-menu: false
show_tile: false
---

<!-- Swap cpp-icon.jpg above for a capture of the physics sandbox, e.g. "The Stack" -->

**C++20 · SDL3 · Dear ImGui · Solo developer**

Caledon is a game engine I'm writing from scratch to understand what happens underneath tools like Unity: how a frame is stepped, how colliders find each other, how a solver settles a pile of boxes, and how game code plugs into an engine that knows nothing about it. It's 2D-first, with the architecture planned around adding 3D later.

<ul class="actions">
	<li><a href="https://github.com/chandlermays/Caledon" class="button">View on GitHub</a></li>
</ul>

## Architecture

The engine is a static library. The game is a separately compiled DLL that the engine loads at runtime through a small module interface, so gameplay code and engine code stay cleanly apart. Inside, the engine is split into subsystems (window, input, rendering, physics, scene and logging) with strict rules about who owns what. For example, engine internals are never handed down to GameObjects or Components.

On top of that sit a GameObject/Component scene model with parenting, deferred destruction and stable IDs, an action-based input system, and a fixed-timestep simulation loop.

## Physics, from scratch

I built a 2D rigid-body physics system in dependency-ordered stages, verifying each one before moving to the next:

1. Shape geometry, bounds and pure geometric queries
2. Raycasts, shape casts and overlap queries
3. Mass, center of mass and inertia
4. Contact manifolds and Unity-style collision and trigger callbacks (Enter, Stay, Exit)
5. An iterative contact solver with restitution, friction, material combine modes and sleeping
6. Capsule and edge colliders, plus collide-and-slide movement

A built-in sandbox shows it working: top-down movement against walls, gravity, bouncing with energy loss, a ball rolling down a ramp, and a heavy ball knocking over a pyramid of boxes.

## What's next

The current milestone is the editor: a Dear ImGui interface modeled on Unity's, with a Project Hub, Hierarchy, Inspector, Project and Viewport panels, Play/Stop inside the editor, and scenes saved as JSON. After that, the first game built on Caledon is a PacMan-style game.

Each milestone is written up in my [LinkedIn dev log](https://www.linkedin.com/in/chandler-mays-40385516b/).

## Dev Log

{% assign entries = site.posts | where: "project", "Caledon" %}
{% if entries.size > 0 %}
<ul>
{% for post in entries %}
	<li><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a> · <em>{{ post.date | date: "%B %-d, %Y" }}</em></li>
{% endfor %}
</ul>
{% else %}
<p>Milestone posts coming soon.</p>
{% endif %}