---
layout: post
title: About Me
description: Gameplay programmer and technical designer
image: assets/images/aboutmephoto.jpg
nav-menu: true
---

I love the mechanics and the behind-the-scenes work of making video games: the systems that let a game tell a great story and pull the player into its world. I've wanted to do this since I was seven years old, when I first played *Halo*. I was mesmerized by that world, and I've wanted to create that same experience for other people ever since.

## How I got here

My path into games actually started in art. I took art classes from middle school through all four years of high school, and my senior portfolio focused on digital artwork. I planned to become an environment artist until my senior year, when I signed up for a computer game programming class. We spent the first half learning the building blocks of scripting in Scratch and the second half in Unity. From there, my interest took off.

After high school, I earned an Associate's degree in Game, Simulation, and Animation Programming from Tarrant County College, where I learned C++ and Unity C#. I then earned my Bachelor's degree in Game Programming from the Academy of Art University in May 2026, going deep into the fundamentals and advanced concepts of C++ while continuing to build in Unity on my own projects.

## What I'm building

**[PolyQuest](project-polyquest.html)** is the project I'm most passionate about seeing through. It began in 2023 as the project from GameDev.tv's *RPG Core Combat* course, which covered combat, enemy AI and pathfinding, level building, stat balancing and code architecture. Since then I've been redesigning and refactoring it to make it truly my own: adding dialogue, quests, inventory and progression systems, and writing the lore and narrative for its world.

**[Caledon](project-caledon.html)** began as a class assignment, building a custom game engine one system at a time (rendering, input, physics and collisions), then using it to build a game in the following class. I finished it, but I wasn't happy with it. The pace of the class pushed me to prioritize getting things to compile and behave over clean architecture, and it left behind hard-coding, bloat and tight coupling.

So after graduating, I started over. That first rebuild fell apart as I worked on the DLL boundary between the engine and the game, so I restarted again, and that restart became Caledon 2.0 and the beginning of my public dev log. This time, eliminating tight coupling was the priority. I removed hidden singletons entirely, because when the engine is a static library, global state can end up duplicated across DLL boundaries and cause subtle, hard-to-track bugs. Caledon now follows Inversion of Control: the host application explicitly registers the systems it needs, and the engine provides an `EngineContext` to reach them. No hidden dependencies, no global state, just explicit ownership and clear boundaries.

I kept building Caledon beyond the classroom because of the technical challenge it represents. It shows that I can build systems that work together cleanly while practicing real design patterns. It's 2D-first, with 3D support planned for the future.

## Why I build in public

I post my progress on [LinkedIn](https://www.linkedin.com/in/chandler-mays-40385516b/) not just to be seen, but to hold myself accountable. I want this career, I want to be part of this industry, and I want to keep growing my skills and knowledge. Sharing my work publicly is a big part of why I'm as consistent as I am today.

## What I'm looking for

I want to contribute to a project that inspires the team building it the same way games inspire me. The role that fits me best is **gameplay programmer**, since building gameplay systems is where most of my experience lies, and I practice **technical design** on my own projects too. I'm happiest in a role where I can give input on how something should be built, both in the code and in how it actually plays.

## Games that shaped me

*Halo* started it all. *Guild Wars 2* is a staple in my life: the story, the progression, building a character and watching them grow through the world of Tyria, plus its art style, its music, and the fact that there's always something to do. Role-playing games have always pulled me in, from *Kingdoms of Amalur* and *Fable* to *Baldur's Gate 3*.

## Outside of code

I share my home with my wife and our five fluffy pets: two cats and three dogs. I'm working on playing piano more seriously, and guitar is next on my list. My wife and I love board games (anything from Unstable Games is a hit) and play *Overwatch* together just about every night.

Thanks for stopping by. You can see what I've been building in [See My Work](1-projects.html), or reach me at [chandler.mays.7@gmail.com](mailto:chandler.mays.7@gmail.com).