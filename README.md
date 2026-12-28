![RE:Forge — rush hour on the fortress bridge](artwork/banners/v2.4/reforge.png)

# RE:Forge

*Strike the earth. Reforge the engine.*

> Urist McMechanic cancels Haul Gear. Still waiting for the next tick.

Urist has been crossing the same bridge for three minutes. In that time, you have made tea. Urist has advanced one tile.

We're reverse engineering Dwarf Fortress and testing faster simulation algorithms in Rust. Our ambition is a playable fortress of thousands of dwarves, each with a job, a grievance and a perfectly good reason to be on that bridge.

## Why the fortress slows down

When a simulation tick takes longer, a dwarf takes more real time to finish the same job. A smoother display alone cannot get the ore to the furnace any sooner. We measure how long each tick takes, including the slow ones.

## Who shut the door?

Put 400 dwarves in one hall and there are 79,800 possible pairs. Last tick, Urist could see the mayor through an open doorway. Neither has moved. Can we reuse the answer?

The bookkeeper just shut the door.

That's the catch. If our shortcut lets Urist see through solid oak, it fails. The pair count illustrates the scale of the problem. We still have to measure which checks the game actually makes.

![RE:Forge.rs — machining a gear, studying a blueprint and dismantling a gearbox](artwork/banners/v2.4/reforge-rs.png)

## Work orders

1. Measure the running game to find expensive work.
2. Reproduce a small part of that work in a standalone benchmark.
3. Compare Rust CPU algorithms and, where useful, CUDA experiments against a reference result.
4. Check whether a change preserves behavior and reduces tick time in real fortresses.

**Research status** — Thousands of dwarves is our goal. We have no verified in-game speedup to announce yet. This public repository shares our approach and [banner gallery](artwork/README.md). The research code is private.

RE:Forge is an independent community project unaffiliated with Bay 12 Games, Kitfox Games or DFHack.
