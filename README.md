![RE:Forge — rush hour on the fortress bridge](artwork/banners/v2.4/reforge.png)

# RE:Forge

*Strike the earth. Reforge the engine.*

We reverse engineer Dwarf Fortress and test faster simulation algorithms in Rust. We want fortresses with thousands of dwarves to stay playable, right down to the last cat chasing a rat across a crowded bridge.

## Why the fortress slows down

When a simulation tick takes longer, a dwarf takes more real time to finish the same job. A smoother display alone cannot get the ore to the furnace any sooner. We measure how long each tick takes, including the slow ones.

## What can we skip without changing the story?

Put 400 dwarves in one hall and there are 79,800 possible pairs. Suppose two dwarves could see each other a moment ago. Neither has moved. Can we reuse the answer?

Someone might have closed a door.

That's the kind of detail an optimization has to preserve. The pair count illustrates the problem. It doesn't tell us how many checks the game actually performs.

![RE:Forge.rs — machining a gear, studying a blueprint and dismantling a gearbox](artwork/banners/v2.4/reforge-rs.png)

## How we test an idea

1. Measure the running game to find expensive work.
2. Reproduce a small part of that work in a standalone benchmark.
3. Compare Rust CPU algorithms and, where useful, CUDA experiments against a reference result.
4. Check whether a change preserves behavior and reduces tick time in real fortresses.

**Research status** — Thousands of dwarves is our goal. We have no verified in-game speedup to announce yet. This public repository shares our approach and [banner gallery](artwork/README.md). The research code is private.

RE:Forge is an independent community project unaffiliated with Bay 12 Games, Kitfox Games or DFHack.
