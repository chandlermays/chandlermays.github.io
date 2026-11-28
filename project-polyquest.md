---
layout: post
title: PolyQuest
description: A narrative-first action RPG in Unity
image: assets/images/pic08.jpg
nav-menu: false
show_tile: false
---

<!-- Replace pic08.jpg above with a gameplay screenshot, and add a GIF below if you have one -->

**Unity 6 · C# · Solo developer · Targeting Steam**

PolyQuest is a 3D action RPG I'm building on my own, from systems and gameplay to the design document and world lore. The player arrives in the Caledon Basin carrying a relic meant for an old captain of a disbanded Order, gets pulled into a conflict with a bandit faction called The Rust, and uncovers an ancient power buried in the Hollowforge. One rule guides the design: **every mechanic should serve the story.**

<ul class="actions">
	<li><a href="https://github.com/chandlermays/PolyQuest" class="button">View on GitHub</a></li>
</ul>

## What I built

- **Branching dialogue:** ScriptableObject node graphs with player choices, conditions, triggered events, a persistent dialogue history, and a close-up dialogue camera.
- **Quests:** unordered objectives with prerequisites, dialogue-gated turn-ins, and objectives that read world state (a cleared camp stays cleared), with rewards paid in the same step that completes the quest.
- **Progression:** levels driven by a growth-curve table, and attribute points that only take effect once the player confirms them.
- **Economy:** a wallet, shops with configurable stock, and weighted enemy loot tables using a seeded XorShift128+ generator.
- **Combat and abilities:** melee and ranged weapons, projectiles, factions, targeted and ground-placed abilities, and cooldowns that persist through saves.
- **Saving:** atomic writes, `.bak` backups with fallback on load, a separate autosave slot, and isolated restores so one bad record can never break a save.

## Testing first

Before adding new features, I stopped and wrote a test suite for the whole codebase: **733 tests**, 455 in Edit Mode (pure logic) and 278 in Play Mode (scenes, prefabs, save/load round trips, dialogue UI, combat).

The rule: a failing test has to mean a real bug a player could hit. I committed the bug-exposing tests red first, so the project history shows each bug being found before the commit that fixed it. The suite found 64 issues across saving, quests, inventory, loot, progression and more, and 60 are now fixed. The rest are combat issues I'm leaving for the redesign.

## What's next

The next milestone is a combat redesign, moving from click-to-move to a third-person action style: WASD movement, a dodge roll with an endurance bar, Tab or click targeting, and fighting on the move. After that comes an expanded Caledon Basin and a playable demo.

Development updates are posted on my [LinkedIn dev log](https://www.linkedin.com/in/chandler-mays-40385516b/).

## Dev Log

{% assign entries = site.posts | where: "project", "PolyQuest" %}
{% if entries.size > 0 %}
<ul>
{% for post in entries %}
	<li><a href="{{ site.baseurl }}{{ post.url }}">{{ post.title }}</a> · <em>{{ post.date | date: "%B %-d, %Y" }}</em></li>
{% endfor %}
</ul>
{% else %}
<p>Milestone posts coming soon.</p>
{% endif %}