# Collide-o-Scope

**Version:** `v 0.1`  
**Author:** © Daniel Callegari  
**Genre:** Surreal 2.5D Puzzle-Platformer  
**Tagline:** *Rotate colliding worlds to mend the sky.*

---

## Overview

**Collide-o-Scope** is a single-page HTML5 Canvas puzzle-platformer set inside the shattered brass lens of a celestial observatory. You play as **Prism**, a sentient shard of mirror-glass navigating 10 handcrafted Shard rooms where two contrasting biomes—the **Volcanic Ember Foundry** and the **Glacial Frozen Meridian**—physically collide along a rotating prismatic fracture seam.

Instead of only jumping between static ledges, you **rotate the entire telescope lens** in crisp 45° magnetic detents. Aligning the fracture seam over molten magma flash-cools it into solid **obsidian platforms** and generates rising **steam updrafts** that lift Prism toward each room's Primary Mirror.

---

## Gameplay Preview

![Collide-o-Scope gameplay screenshot](Game_01.jpg)

## Play Online

Play the game at [profdcallegari.github.io/collide-o-scope/collide_o_scope.html](https://profdcallegari.github.io/collide-o-scope/collide_o_scope.html).

---

## Core Mechanics

* **Magnetic Ring Rotation (45° Detents):** Spin the brass aperture to sweep the glowing collision seam across the room. A faint dotted brass ghost arc previews the incoming alignment before it locks into place with hitstop, screen shake, and a crystalline ping.
* **Refraction Focus (Slow-Motion):** Hold Focus to slow world physics down by 70% while keeping ring rotation responsive at full speed—ideal for stress-free mid-air alignments.
* **Responsive Platforming:** Includes variable jumps, **Refract Dash**, **coyote time**, **jump buffering**, squash-and-stretch geometry, and an **Anti-Crush Safety Rule** that cleanly pops Prism out if a solid platform rotates onto them.
* **Hazards & Death Effect:** Falling below the bottom of the lens, touching uncooled molten magma, hitting icicle spikes, or colliding with patrolling Ember Orbs triggers a brief screen flash, shake, chromatic pulse, a descending crystalline shatter sound, and a glass-shard burst before smoothly respawning.
* **Procedural Web Audio:** Features a serene **D Dorian music box / glass harp** melody with warm pad swells and tactile foley (latch clicks, lock chimes, jumps, landings, dashes, and shatter effects)—all synthesized directly via the Web Audio API with zero external audio files.

---

## Color Roles

Understanding the color palette is key to solving each Shard:

| Color / Element | Role & Behavior |
| :--- | :--- |
| **Orange / Red (Magma)** | Molten hazard when outside the seam. Rotate the fracture seam over it to cool it into solid stone. |
| **Black / Cyan Edge (Obsidian)** | Cooled, solid magma platform with active vertical **steam updrafts** rising above it. |
| **Teal / Ice (Glacial)** | Always solid frozen platforms and sharp **icicle spikes** (avoid contact with spikes). |
| **Dark Stone** | Always solid Observatory ruin platforms. |
| **Glowing Crimson Orbs** | Patrolling ember hazards that shatter Prism on contact. |

---

## Controls

| Action | Keyboard / Mouse | Touch / Mobile |
| :--- | :--- | :--- |
| **Move** | `A` / `D` or `←` / `→` | `◀` / `▶` |
| **Jump** | `Space`, `W`, or `↑` | `▲` |
| **Refract Dash** | `Shift` | `✦ Dash` |
| **Rotate Lens (45°)** | `Q` / `E`, Scroll Wheel, or Click Canvas | `⟲ Q` / `⟳ E` |
| **Focus Slow-Motion** | Hold `Ctrl`, `C`, or `↓` | `◎ Focus` |
| **Reset Room** | `R` | `↺ Reset` button |
| **Next Level** | `Space` (when the level-complete card is shown) | Tap `Next Shard` |

---

## Levels (10 Shards)

1. **Shard I — The Fracture:** Learn to rotate the seam over magma to create obsidian stairs and steam updrafts.
2. **Shard II — Steam Ascent:** Use a vertical steam geyser to reach the glacial canopy.
3. **Shard III — The Focal Point:** Chain obsidian steps and avoid your first patrolling Ember Orb.
4. **Shard IV — Ember Drift:** Time your bridge crossings around oscillating vertical and horizontal orbs.
5. **Shard V — Frostbite Ridge:** Navigate tight glacial ledges lined with icicle spikes.
6. **Shard VI — Thermal Spiral:** Link two rotating steam updrafts while weaving past floating embers.
7. **Shard VII — Obsidian Gauntlet:** Precision jumps across alternating lava seams guarded by twin orbs.
8. **Shard VIII — Mirror Labyrinth:** Use Refract Dash to dart past fast crimson orbs.
9. **Shard IX — Shattered Meridian:** Combine Focus slow-motion with mid-air ring rotations.
10. **Shard X — The Grand Kaleidoscope:** Final ascent uniting every steam updraft, obsidian step, spike, and ember orb.

---

## How to Run Locally

`collide_o_scope.html` is completely self-contained (all HTML, CSS, Canvas rendering, physics, and Web Audio live in one file):

1. Save `collide_o_scope.html` to your computer.
2. Double-click the file to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Click **Play** to enter Shard I (audio unlocks automatically on first interaction; toggle anytime with the **Audio** button).

*Note: The display fonts `Cinzel` and `Inter` load from Google Fonts when online and gracefully fall back to system serif/sans-serif fonts offline.*