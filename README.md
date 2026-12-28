![RE:Forge — rush hour on the fortress bridge](artwork/banners/v2.4/reforge.png)

# RE:Forge

*Strike the earth. Reforge the engine.*

[Urist's roadmap](ROADMAP.md) · [Similar projects](SIMILAR-PROJECTS.md) · [Banner gallery](artwork/README.md)

> Urist McMechanic cancels Haul Gear. Still waiting for the next tick.

Urist has been crossing the same bridge for three minutes. In that time, you have made tea. Urist has advanced one tile.

We're reverse engineering Dwarf Fortress and testing faster simulation algorithms in Rust. Our ambition is a playable fortress of thousands of dwarves, each with a job, a grievance and a perfectly good reason to be on that bridge.

## What counts as a faster fortress?

We'd like you to be able to welcome the next migrant wave, dig another hundred bedrooms and keep the cats. All of them. The bookkeeper has lodged a formal objection.

The game advances in little steps called **simulation ticks**. Each one takes real time to work out. Drawing the bridge more often won't get Urist across it any sooner. We want each tick to take less time, especially the occasional long one that makes the whole fortress lurch.

There's one condition. **Urist gets to make exactly the same bad decisions.**

## Surely there's a shorter way to the workshop

There are two ways round a pillar. Both are twelve steps long. Urist takes the left passage and meets a goblin. Suppose we find a faster way to calculate the route, but it sends him right.

Same distance. Considerably different afternoon.

That's why we're interested in how dwarves find their way through a busy fort. When a hundred new arrivals need somewhere to sleep, how many routes does the game work out? How much ground does it search each time? Could several searches share some of that work and still send every dwarf down the same passage, in the same order?

## Who shut the door?

Put 400 dwarves in one hall and there are 79,800 possible pairs. Last tick, Urist could see the mayor through an open doorway. Neither has moved. Can we reuse the answer?

The bookkeeper just shut the door.

If our shortcut lets Urist see through solid oak, it fails. If we throw away every sight check in the fortress whenever anyone shuts a door, we may spend the whole tick doing them again. We'd like to know exactly which answers that door could change.

And those 79,800 pairs are *possible* pairs. In a crowded arena, we found the game spending a good deal of time on one particular sight check. In a working fortress with far more creatures scattered about, the same check took up very little of the simulation thread's time. A headcount alone would have sent us digging in the wrong place.

![RE:Forge.rs — Urist puzzles over upside-down plans between a buzzing mill and a clanking gearbox](artwork/banners/v2.11/reforge-rs.png)

## Work orders from the mechanics' guild

1. **Find out where the time went.** We use DFHack and profiling tools to look inside slow ticks on copies of real saves. We compare the same fortress before and after a migrant wave.
2. **Bring the job back to the workshop.** Record the inputs to one calculation and replay them in Rust. Give each proposed shortcut the same work and check every answer against a simple reference. If both versions count twelve goblins, we still want to know whether they're the *same* twelve goblins.
3. **Give the GPU a fair trial.** A CPU can often skip work it has already done. A GPU can do many similar jobs at once. Our CUDA experiments count the time to send the work over and get the answers back. Urist is waiting for the answer.
4. **Take it back to the fortress.** Eventually we'd like a DFHack plugin to hand selected jobs to Rust and return the answers in time for the game to use them. Before we call that a win, we need to show that the answers agree with the game and whole ticks get faster across repeated runs.

Our ambition is simple. By the time Urist gets the gear to the workshop, your tea is still hot.

> Urist McMechanic cancels Install Gear Assembly. Needs mechanisms.

**Research status** — Thousands of dwarves is our goal. We have no verified in-game speedup to announce yet. The research code is private. [Urist's roadmap](ROADMAP.md) follows the investigation from the migrant wave to the next experiment. [Similar projects](SIMILAR-PROJECTS.md) introduces the people whose work we're learning from.

RE:Forge is an independent community project unaffiliated with Bay 12 Games, Kitfox Games or DFHack.
