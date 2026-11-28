---
layout: post
title: "Caledon Milestone 4: 2D Physics"
description: "A layered 2D physics system: SAT collision, a sequential-impulse solver, collide-and-slide, and collision events across the DLL boundary."
project: Caledon
---

<!-- Video: upload your clip to assets/videos/ and uncomment:
<video controls muted playsinline style="width:100%"><source src="{{ site.baseurl }}/assets/videos/FILE.mp4" type="video/mp4"></video>
-->

After a few weeks of development, I'm proud to share that Milestone 4 has given Caledon a 2D physics system! Entities now have mass and velocity, with solid collision detection and resolution, rather than simply existing as positions on the screen. This milestone took longer than I initially anticipated, largely because implementing physics required building quite a few more supporting components than I originally expected.

## What I built

- **Layered architecture:** a pure-math core (shape queries, distance, casts, manifolds, mass) with no knowledge of components or scenes. A `PhysicsScene2D` simulation layer on top. A `Physics2DSubsystem` facade over it. `Collider2D` and `RigidBody2D` components that gameplay code talks to.
- **Collision detection:** box, circle, capsule, edge, and composite colliders. Contact manifolds are generated with SAT and reference/incident edge clipping. Raycasts, linecasts, circle casts, and overlap queries run through the same shape pipeline, with layer masks for filtering.
- **Sequential-impulse contact solver:** warm starting, Coulomb friction, restitution, and a separate position-correction pass so resting contacts don't gain energy. The structure follows Erin Catto's Box2D solver design. Bodies that stay still fall asleep and wake when touched.
- **Collide-and-slide:** kinematic characters get their own movement path (movement, gravity, and surface-anchor phases), separate from the dynamic solver.
- **Collision events:** `OnCollision` and `OnTrigger` Enter/Stay/Exit callbacks are dispatched to components on both colliders' GameObjects. They work across the DLL boundary from Milestone 3, so game modules react to physics without the engine knowing about them.

To test it, I built five Sandbox scenes: top-down walls, gravity, bounciness, a rolling ball on a ramp, and a 15-box pyramid knocked down by a heavy ball.

## Next up

Editor tooling. Now that entities have physical presence, I want to start building the panels to inspect and tweak them.