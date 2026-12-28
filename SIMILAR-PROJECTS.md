![RE:Forge — engineers compare plans over a cascade of waterwheels](artwork/banners/v2.2/reforge-rs.png)

# Similar projects

[RE:Forge](README.md) · [Urist's roadmap](ROADMAP.md)

> Urist McMechanic went to borrow a wrench. He came back with seven notebooks and a very high opinion of the neighbouring fortresses.

Plenty of people have looked at a late-game fortress crawling along and decided to do something about it. Here are seven projects we admire, what each one does well and the questions they've given us for RE:Forge.

## DFHack

**[DFHack contributors](https://github.com/DFHack/dfhack) · [How timestream works](https://docs.dfhack.org/en/latest/docs/tools/timestream.html)**

Our workshop rests on theirs. DFHack gives the community tools to inspect a running fortress and write scripts and plugins. We use it to record what happens as the game advances.

Take *timestream*. It adjusts how actions and the calendar advance when the game struggles to keep up. We appreciate how clearly the team explains what that means for a dwarf walking one tile. Our question is how much sooner the computer can finish each original tick while keeping every step of that walk.

## DFCore

**[Miradore on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3845981410) · [Public launcher](https://github.com/miradore-xyz/dfcore-launcher)**

DFCore tackles rendering and simulation together. Miradore describes grouping nearby creatures by location and remembering which tiles block sight. We particularly like the attention paid to doors. A perfectly good answer can expire the instant the bookkeeper closes one.

We'd like to see how little we can recalculate when that happens, then measure whether the savings reach the player. A fair comparison with DFCore needs the same save, compatible builds and equivalent work. **We have no head-to-head result yet.**

## Rustfort

**[GordonMohrin on GitHub](https://github.com/GordonMohrin/rustfort) · [Determinism test](https://github.com/GordonMohrin/rustfort/blob/e0e3a9e6ccd8f4a8bb2dab2f8b4afbea14f57c40/crates/rf-sim/tests/determinism_stress.rs)**

Rustfort takes a copy of a running fort through DFHack and continues it in a separate Rust simulation. Its [pathfinding design](https://github.com/GordonMohrin/rustfort/blob/e0e3a9e6ccd8f4a8bb2dab2f8b4afbea14f57c40/crates/rf-sim/src/lib.rs#L5-L13) lets workers find routes in parallel and hands the answers back in request order.

The bit we'd frame above the workbench is the test that changes the number of workers and checks the world at intervals. We'd like to borrow that discipline and also check the first step where our answer differs from Dwarf Fortress itself.

## DFPulse

**[Micromanner on GitHub](https://github.com/Micromanner/DFPulse)**

DFPulse turns live positions and tasks into a three-dimensional picture of fortress traffic. It draws a useful distinction between the crowd *going through* the tavern and the crowd that came to stay.

We'd like to put a clock beside that map. Does a busy staircase cause repeated searches, or are a hundred dwarves happily following routes they already have?

## River Stabilizer

**[grungeisdead on Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3848457309)**

The author spotted a wonderfully dwarven problem. Water at a river exit can rise and fall across the depth where a tile becomes walkable. The mod steadies the water at troublesome exits.

That gives us a precise clue to investigate. When the game has a slow tick, did a patch of ground just change from passable to impassable again? We'd like to measure the cost while leaving the river free to misbehave.

## dwarfforker

**[marcuspenate on GitHub](https://github.com/marcuspenate/dwarfforker)**

This Linux DFHack plugin moves autosaving into the background so the fortress can keep running. We like the choice of problem. A player can have an excellent average tick rate and still spend a thoroughly memorable stretch staring at an autosave.

That's why we want to account for long interruptions separately. A slow save and a slow search for the dining room deserve different repairs.

## DFmark for Windows

**[vorsgren on GitHub](https://github.com/vorsgren/DFmark-windows)**

DFmark times world generation and a year of play after embark. Its instructions cover the unglamorous details that make a benchmark useful, right down to leaving the game window alone.

We want that same care in comparisons of established forts. Reload the same starting point, change the order of the runs and keep the slow ones in the ledger.

---

Thank you to the authors, maintainers and testers who shared their work. If one of these projects solves your fortress's particular misery, follow the link and give its makers the credit.

> Urist McMechanic has returned the wrench. It is now encrusted with cabochons of microcline.
