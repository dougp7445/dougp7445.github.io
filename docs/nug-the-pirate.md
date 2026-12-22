---
layout: default
title: Nug The Pirate
description: A 2D top-down adventure game written in C++23 on SDL3.
---

<img src="{{ '/assets/nug/nug-portrait.png' | relative_url }}" alt="Portrait of Nug, a pink lizard-like pirate with one fang" width="240" style="float: right; margin: 0 0 1em 1.5em;">

# Nug The Pirate

Nug is a kobold with dreams of becoming a famous pirate. **Nug The Pirate** is a 2D adventure
game where Nug sneaks, picks locks, dodges traps and fights through caves and
forests full of kobolds, cave bugs and other trouble.

The game is written from scratch in **C++23** on **SDL3**. Its own level
editor and sprite editor are built from the same code.

<div style="clear: both;"></div>

![The cave start screen: a cooking pot over a fire beside an underground pool]({{ '/assets/nug/cave-start-screen.jpg' | relative_url }})

## What Nug can do

- **Sneak.** In Stealth, enemies take longer to notice Nug, and an attack
  from hiding becomes a sneak attack. A shot from the shadows sends enemies
  off to search instead of straight into a fight.
- **Pick locks and disarm traps.** Locked chests and doors can be picked.
  Armed traps can be disarmed, or they can spring on Nug if he's careless.
- **Find things.** Find spots traps before they go off and shows footprints
  left on the ground. It also widens how far Nug can see as it levels up.
- **Fish.** With the right tool, Nug can catch fish from any fishable water.
- **Fight.** Fights are turn-based. Nug can attack in melee, fire a flintlock
  or throw things, sprint, or flee. Enemies take their own turns: they
  attack, retreat, heal, and grab any better gear they can see.

Abilities get better with use. Every one has four milestone badges, from
Novice up to Master.

## The world

- **Line of sight and lighting.** Nug only sees what's actually in view, and
  the map remembers the places he has explored.
- **Living enemies.** Some enemies stand guard, some wander and some patrol.
  They notice Nug, chase him, react to noise, and pull their friends into a
  fight.
- **Quests, dialogue and shops.** Talk to characters, take on quests, and
  trade for gear, potions and poultices.
- **Footprints and tracks.** Characters leave footprints that fade over
  time, so you can follow a trail.
- **Campaigns and saves.** Levels are linked into a campaign, and the game
  saves your progress.

## The tools

The game comes with two editors, built from the same engine:

- **Level Editor**: lay out floors, walls, doors, roofs, chests, traps,
  enemies, spawn points and patrol routes.
- **Sprite Editor**: draw and animate the game's sprites, from Nug himself
  to potions, keys and blood splatters.

{% if site.data.nug_updates and site.data.nug_updates.size > 0 %}
## Recent updates

<div role="region" aria-label="Recent updates" tabindex="0" style="max-height: 8em; overflow-y: auto; margin: 0 0 20px; padding: 0.75em 1em; border: 1px solid #e5e5e5; border-radius: 4px;">
<ul style="margin: 0; padding-left: 1.25em;">
{%- for update in site.data.nug_updates %}
<li><strong>{{ update.merged }}</strong>: {{ update.title | escape }}</li>
{%- endfor %}
</ul>
</div>
{% endif %}

## Under the hood

| | |
| --- | --- |
| Language | C++23 |
| Graphics, input, audio | SDL3 (with SDL3_image, SDL3_ttf, SDL3_mixer) |
| Other libraries | POCO C++ Libraries, nlohmann/json |
| Build | CMake 4 with Ninja, MSVC (Visual Studio 2022) |
| Tests | googletest |
| Platform | Windows (x64) |

## Source

The code lives at
[github.com/dougp7445/NugThePirate](https://github.com/dougp7445/NugThePirate).

[← Back to the homepage]({{ '/' | relative_url }})
