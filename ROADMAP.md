![RE:Forge — a cutaway fortress with mushroom farms, a tavern and a foundry](artwork/banners/v3/reforge.png)

# Urist's roadmap

[RE:Forge](README.md) · [Similar projects](SIMILAR-PROJECTS.md)

> Urist McMechanic has been elected mayor.
>
> Urist McMechanic has promised a bedroom for every dwarf.
>
> Some migrants have arrived.

We'd like a fortress of thousands to stay playable for years. Every dwarf still gets a turn, every job still takes its proper share of game time, and the mayor still has to explain why all the bedrooms are on the wrong side of the river.

**We're investigating what slows the game down. We haven't demonstrated an in-game speedup yet.**

## What we've measured

**In the fortress.** We timed the original game with DFHack on copies of a real fort. We also brought in enough migrants to reach 1,000 dwarf citizens. While everyone was finding their feet, work that looks like route planning took up a large part of some very slow ticks. It rose and fell as the wave progressed. We still need to see what happens in a large fort where everyone has long since unpacked.

**On the workbench.** We recorded where dwarves stood in an arena and gave Rust and CUDA the same invented walls and rules for checking sight. When hardly anyone moved, the CPU could reuse most answers from the previous snapshot. When enough dwarves moved or the walls changed, the GPU could win by checking everything again. That's a result for our little model. The game has its own rules.

## On the manager's desk

| Work order | What we'll look for next |
| --- | --- |
| **Find the queue for the bedrooms** | Count how often dwarves ask for routes, how far they search and how often they fail. Compare new arrivals with a settled large fortress. If the cost fades once everyone moves in, we'll narrow the problem to migration. |
| **Catch the tenth tick** | On smaller saves from the same world, every tenth tick tended to take longer. We saw it even with the stack sampler off. Find out which update runs then and check whether it happens in another world. |
| **Find out who's waiting for whom** | Several CPU threads can work at once. If three miners dig for a minute together, Urist waits a minute. We need to measure how long the simulation actually stops to wait for their work. |

## One staircase, two hundred requests

Say two hundred thirsty dwarves want the same tavern. Could we start at the taproom and work backwards once, giving each dwarf the next step from wherever they stand?

The first dwarf locks a hatch behind her. The second can no longer get there.

That's the sort of case we want on the workbench **before** we pick an algorithm.

1. **Write down what the game did.** Capture requests in order, including failed searches. An empty route could mean “couldn't get there” or “never asked.” We need to tell those apart.
2. **Build a simple Rust reference.** Try stairs, ramps, water, blocked doors and two equally short paths round a pillar. Check each step against the game's choices. A different turn can put Urist in front of a different goblin.
3. **Try doing less work.** Reuse memory between searches, share work when dwarves have the same destination and movement rules, and try independent searches on several CPU cores. Apply answers in the original order. If an earlier dwarf changes a later choice, stop sharing there.
4. **Give the GPU a job it can finish in time.** If enough independent requests arrive together, try keeping the map on the GPU and sending just the changes. Charge the experiment for waiting, moving data and returning usable routes. Keep the fastest correct CPU version for comparison.

## What earns a masterwork mark?

We still need a reliable way to let the game use an answer and fall back to its own calculation. Until then, the experiments stay on the bench.

**First, the bookkeeper checks the work.** Independent reviewers would compare the original game with itself across reloads, then check our version for changes in routes, job order, combat, inventories and save behaviour. One reproducible, unexplained difference sends the mechanism back to the workshop.

**Then we bring out the stopwatch.** Reload the same save with the same settings, vary the run order and compare against the original simulation with DFHack and the same logger. Include [DFCore](SIMILAR-PROJECTS.md#dfcore) separately when we can verify equivalent rules and workloads.

- **Speed.** Compare the average milliseconds per tick for each pair of matched reloads. Our **proposed target** is a median reduction of at least **10%** against each comparison separately. For a run averaging 70 ms per tick, that means getting down to 63 ms. If ordinary variation could explain the difference, the bookkeeper leaves the page unsigned.
- **Smoothness.** Count the share of ticks lasting **100 ms or more**. For a smoother-play claim, that share should fall repeatedly and the slow end of the distribution (the 95th percentile) should hold steady or improve.

Repeat on another large save and different hardware. Check the little starter fort, too. Seven dwarves shouldn't have to wait for a thousand.

> Urist McMechanic has mandated the construction of one mechanism.
>
> The manager has requested a second mechanism for comparison.
