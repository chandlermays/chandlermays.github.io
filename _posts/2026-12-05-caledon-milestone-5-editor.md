---
layout: post
title: "Caledon Milestone 5: The Editor"
description: "A Dear ImGui editor: Project Hub, Hierarchy and Inspector with undo/redo, Scene and Game views, and a Play mode that always restores the scene."
project: Caledon
---

<!-- Video: upload your clip to assets/videos/ and uncomment:
<video controls muted playsinline style="width:100%"><source src="{{ site.baseurl }}/assets/videos/caledon-milestone-5-editor.mp4" type="video/mp4"></video>
-->

Until now, every Caledon scene was hard-coded in C++. With Milestone 5, Caledon has its own editor, built with Dear ImGui. Scenes are now built visually, saved as data, and run by the game exactly as authored.

In the video, I create a new project from the Project Hub, build a floor and a ball in the editor, give the ball a collider, a rigid body and some bounciness, and press Play.

## What's new

- **Project Hub:** create or open projects, with a recent-projects list
- **Hierarchy and Inspector:** create, rename, re-parent and edit objects, with full undo/redo
- **Project panel:** browse, create, rename and delete assets
- **Scene and Game views:** an editor camera with selection, move tools and gizmos, plus a Game view through the scene's main camera
- **Play mode:** runs a copy of the scene with its own physics world, so Stop always restores the scene exactly as it was

## A few design decisions I'm proud of

- **Reflection.** Every component describes its own properties once. That single description drives the Inspector, scene saving and Play-mode copies.
- **Stable object IDs instead of raw pointers.** Undo/redo, selection and Play mode all keep working when objects are deleted and recreated.
- **Scenes are human-readable JSON.** They diff cleanly in Git.

The physics demo scenes from Milestone 4 were rebuilt entirely in the editor, and the hard-coded sandbox is gone. Caledon now plays only what's authored in the editor.

## Next up

I'm switching back to PolyQuest for its Milestone 2: a combat and controls redesign. I'm fully replacing click-to-move with action combat: a third-person camera, WASD movement, Tab targeting, a dodge roll with endurance, and fighting on the move.