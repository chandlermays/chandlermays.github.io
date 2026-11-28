---
layout: post
title: "PolyQuest Milestone 1: Testing the Foundation Before Building On It"
description: "733 tests, 64 issues found, and the design decisions that came out of fixing them."
project: PolyQuest
---

I'm developing two projects side by side: Caledon, my custom C++ game engine, and PolyQuest, my RPG in Unity. I plan to alternate between them by milestone: when I finish a milestone on one, I'll switch to the other for its next one. Two weeks ago I posted Caledon's latest milestone: Physics. Since then I've been back on PolyQuest, and this is Milestone 1 of my return.

Before I redesign PolyQuest's combat and expand its world, I wanted to be confident that what's already there actually works. So this milestone added no new features. I wrote a test suite for the whole codebase and then fixed everything it found.

## The approach

I wrote 455 EditMode tests and 278 PlayMode tests. Every test asserts how the game should behave, not how it currently does. When a test failed, it meant a real bug or an edge case a player could hit. I committed the failing tests before fixing anything, so the project history shows what the tests caught. Then I worked through the issues one system at a time, from Abilities to Wallet: 64 in total.

## Decisions that came out of it

- **Saving:** saves write to a temporary file first and swap in only once the write is complete, and each save keeps a backup. A corrupt file is moved aside instead of overwritten. Automatic events write to their own autosave, so they never overwrite the player's manual save.
- **Progression:** every row of the progression tables now comes from one exact growth curve. Before, each row was built from the previous rounded row, so rounding errors piled up. The max level is now simply the length of the table instead of a placeholder cap.
- **Quests:** objectives can read world flags (like a cleared bandit camp), so work done before accepting a quest still counts. Turn-ins can never be satisfied in advance.
- **Conditions:** if no system can answer a condition, it fails closed instead of quietly passing.
- **Inventory and loot:** a pickup that doesn't fit stays in the world instead of disappearing, and loot can never drop a stack of zero.

## Where it stands

60 of the 64 issues are fixed. All 455 EditMode tests pass, and 276 of the 278 PlayMode tests pass. The remaining failures are combat and content issues I'm deliberately leaving for the redesign, since those systems are about to be rebuilt anyway.

## Coming in Milestone 2

The redesign: combat built around dodging and moving while fighting, and a larger Caledon Basin to explore. It can rely on a foundation that's now tested.

But first, it's back to Caledon for its next milestone.