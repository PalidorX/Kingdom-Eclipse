# Kingdom Eclipse — Game Design

A location-based mobile JRPG. You walk the real world, fight battles generated from the actual ground you're standing on, and build a floating kingdom in the sky with the heroes you find along the way.

---

## The Premise

The surface world has fallen. Nobody lives down here anymore — the streets, buildings, and parks of the real world render as beautiful ruins. Civilization survives on floating islands above the clouds, anchored by Kingdom Crystals. You are the founder of a new kingdom, rebuilding from nothing.

## The Core Loop

**Walk → Fight → Recruit → Build → Dedicate → Repeat, stronger.**

1. Walk around in real life; things spawn near you every day.
2. Fight battles on terrain copied from the real map under your feet.
3. Earn gold, materials, XP, and Job Points.
4. Recruit heroes and grow them through the job system.
5. Spend resources building up your kingdom, which unlocks deeper jobs.
6. Eventually, give your greatest heroes to the kingdom permanently.

## The Surface (the real world)

- The overworld **is your actual neighborhood**, redrawn as JRPG terrain from live map data. Roads become roads, rivers become rivers, buildings become ruins.
- You only interact with things within a short walking radius of your real position — the game wants you to move.
- Fresh content spawns daily around wherever you are: loot caches, resource nodes, monsters, a named daily boss, stranded heroes, and dungeons.
- Dungeons attach to real points of interest. **Bigger real-world places make bigger dungeons** — a corner store might hide a 2-floor cellar; a stadium hides an 8-floor epic.

## Battle

- Auto-battler on a small grid cut directly from the map where the fight happens. Real water blocks movement, real forests give cover, real roads are open lanes.
- You do the strategy up front: pick up to 6 heroes and place them, then watch it play out.
- Heroes build mana and fire ultimates. The biggest ultimates **reshape the terrain itself** — fire burns forests away, ice freezes water into walkable ground, meteors crack mountains.
- Multi-floor dungeons carry wounds forward. A hero who falls is out **for the rest of that run** — not dead forever, but the run gets harder.
- You only earn rewards by winning. Losing costs time, not heroes.

## Heroes & Jobs

- Nine jobs in three schools: Knight → Vanguard / Bulwark, Rogue → Ranger / Assassin, Mage → Sorcerer / Cleric.
- Job Points bank into whatever job a hero is currently wearing, and are spent on that job's skill tree. Tree progress is permanent.
- Advanced jobs are **double-gated**: the hero must have mastered the basics of the parent job, *and* your kingdom must have built that job's school. Your town's growth is every hero's growth.
- Every hero permanently records **where and when they were found** — a hero recruited on your street carries that street's name forever.

## Recruitment

- Recruiting is free; it's gated by what you've built, not what you've paid.
- The tavern offers a few candidates at a time. Candidates whose school you haven't built yet appear **locked, naming the building they need** — seeing what you can't have yet is the carrot.
- Wild heroes also appear out in the world, stranded on the surface.

## The Kingdom (the floating island)

- Your home base: a floating island with the Kingdom Crystal at its sacred center. Nothing may be built on the crystal.
- You place buildings (town hall, farm, homes, tavern, job schools…) and landscape freely with paths and trees.
- The town is **alive**: visitors arrive through the crystal, walk your paths to a building for a stated reason (resting at the inn, petitioning the crown), then leave the way they came. Retired heroes stroll as residents.
- Layout matters on principle: it's your town, it should look like one — and one day it may need defending.

## Dedication & the Wall of Honor (the long game)

- The emotional core of the game. Once a hero has lived a real career, you may **dedicate** them to a building — permanently. They serve it forever and raise its star rank.
- A building's power is capped by the accomplishment of the heroes given to it. Great buildings require great sacrifices.
- Every dedication is carved on the Wall of Honor: name, job, deeds, where they were found, and the date. Your kingdom's history is a list of the people you gave up to build it.
- Retiring a hero to be a villager is reversible. Dedication is not. That contrast is deliberate.

## Economy

- Four resources: gold, wood, stone, crystal — earned by playing, spent on building. No purchases, no energy system.
- The kingdom produces a little while you're away, capped so the game never demands daily logins.

---

## Design Decisions We've Made

- **Couch-first onboarding.** The entire first session — first hero, first battle, kingdom founding, first dungeon — works without leaving your home. Walking is the game's engine, but never its tutorial gate.
- **The real world is the content.** We generate terrain, battlefields, and dungeon scale from actual map data instead of authoring levels. The "generated from the actual ground you're standing on" moment is shown off in the very first battle.
- **Old-JRPG presentation, not realism.** Kingdom buildings are compact stylized facades, not to-scale structures. Pixel art, chunky tiles, readable at phone size.
- **Buildings gate progression, not currency.** Jobs, recruits, and upgrades unlock through what you've constructed, so the kingdom is the progression system, not a side activity.
- **Permanence is the premium emotion.** Permadeath is scoped to a single run (forgiving), but dedication is forever (weighty). The game's rarest decisions are irreversible on purpose.
- **Win-only rewards.** No XP for losing keeps battles meaningful without punishing experimentation with permanent loss.
- **Heroes are places and dates.** Found-location and found-date are first-class identity, tying your roster to your real life's geography.
- **Respect the player's movement.** GPS jitter never moves your character; real movement animates smoothly; the map always extends past what you can see. The world should feel solid, not glitchy.
- **No monetization in the prototype.** Everything is earnable; the design is tuned for fun first.

*This document describes design intent. Details and numbers live in the code and will change as the prototype evolves.*
