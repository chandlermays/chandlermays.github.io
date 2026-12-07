---
layout: post
title: "Caledon Milestone 5: The Editor"
description: "A Dear ImGui editor with a Project Hub, Hierarchy, Inspector, Scene and Game views, undo/redo, and a Play mode that runs an isolated copy of the scene."
project: Caledon
---

<video controls muted playsinline style="width:100%"><source src="{{ site.baseurl }}/assets/videos/caledon-milestone-5-editor.mp4" type="video/mp4"></video>

Until now, every Caledon scene was hard-coded in C++. With Milestone 5, Caledon has its own editor, built with Dear ImGui. Scenes are now built visually, saved as data, and run by the game exactly as authored.

In the video, I create a new project from the Project Hub, build a floor and a ball, give the ball a collider, a rigid body and some bounciness, and press Play.

## What I built

- **Project Hub:** create or open projects, with a recent-projects list. Each project is a self-contained folder with a `.caledon` manifest, its assets, and its game module. The editor loads the module the project names, and a module that fails to load is reported instead of stopping the project from opening.
- **Hierarchy and Inspector:** create, rename, duplicate, re-parent and reorder objects, add and remove components, and edit their properties. Editing is multi-select aware, and every change can be undone and redone.
- **Project panel:** browse the project's assets, open scenes, and create, rename, move and delete files. Deletes go to the Recycle Bin.
- **Scene and Game views:** an editor camera with panning, zoom-to-cursor, click and box selection, a move gizmo with grid snapping, and overlays for the grid, selection, colliders and camera bounds. The Game view renders through the scene's main camera at the project's reference resolution.
- **Play mode:** Play, Pause and Step. Play runs a copy of the scene in its own physics world, so Stop always returns the scene exactly as it was, and edits made while playing are never saved by accident.

## Design decisions

- **Reflection, described once.** Each component describes its properties a single time. That description drives the Inspector, scene saving, and the Play-mode copy, for engine components and game components alike, without the engine ever including ImGui.
- **Stable IDs instead of raw pointers.** Every GameObject has a 64-bit ID. Undo/redo, selection and Play mode refer to objects by ID, so they keep working when objects are deleted and recreated.
- **Human-readable scenes.** Scenes are saved as JSON: a flat list of objects with parent IDs, and components stored as named properties. They diff cleanly in Git, and older files keep loading as components gain new properties.
- **World units.** The world now uses units with +y up, and the camera converts to pixels, matching the physics engine's metre-based tuning.

The physics demo scenes from Milestone 4 were rebuilt entirely in the editor, and the hard-coded sandbox is gone. The game now plays only what was authored in the editor.

## Next up

Milestone 6, Gameplay Foundations: an automated test suite, script lifecycle callbacks (Awake, Start, OnEnable...), textures, object references and prefabs. Together they lead to the first playable slice of PacMan.