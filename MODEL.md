# Can a work acquire the capacity to generate more work?

[Fine Day](README.md) · Proposed design, 24 December 2026

Imagine a singer who would never have recorded a particular refrain without a poem. A later producer could use that refrain without ever seeing the poem. Removing the poem **before recording** might change everything. Removing it **after recording** might change nothing.

That is the distinction between helping a useful intermediate come into existence and remaining necessary to use it. It also suggests two different ways to be wrong. The producer’s independence from the text cannot erase its earlier role. A documented line of descent cannot establish that another starting point would have worked any worse.

## Run the comparison at both moments

Use unfamiliar works available for study. Select matched alternatives in advance. Repeat across independent works and creators. Historical recordings motivate this design. We cannot rerun 1983.

1. **Before creation.** Randomly assign creators a source $x$ or matched alternative $b$. Give both groups the same initial brief and budget. Keep every attempt, including failures. Call their outputs $Y_x$ and $Y_b$. Score immediate appeal separately.
2. **Change the objective.** Draw a new brief from a previously fixed set hidden from the first creators. For example, the first task might favor an intimate interpretation and the next might require material suitable for collective movement. Use new participants who cannot consult the first creators.
3. **After creation.** For each source and rendition, randomly assign independent second creators to the four conditions below. Equalize time, tools and number of attempts. Use anonymous materials. Conceal popularity, ancestry and prior ratings. Log exposure, access costs and prior familiarity.
4. **Evaluate.** Blind assessors to condition. Use the same tasks and scoring rules across arms. Estimate uncertainty across independent starting works and first creators. Ten descendants of one recording still share one parent.

| Second creator receives | Mean score | Question |
|---|---|---|
| Brief alone | $M_{00}$ | What can creators already do? |
| Source alone | $M_{10}$ | How useful is direct access? |
| Rendition alone | $M_{01}$ | Can the intermediate carry value forward on its own? |
| Source and rendition | $M_{11}$ | Does access to both help or distract? |

Run this table for both starting conditions. Let $M_{ij}(x)$ average over first creators, second creators and hidden briefs when the initial source was $x$. The brief stays fixed across the four conditions for each task. Score a failed handoff under a prespecified fallback rule and report the failure rate.

| Contrast | Interpretation |
|---|---|
| $M_{01}(x)-M_{01}(b)$ | Does the initial choice matter downstream when the second creator sees only the rendition? |
| $M_{11}(x)-M_{01}(x)$ | Once a rendition exists, how much does restoring direct access to the source help? |
| $M_{11}(x)-M_{10}(x)$ | Does inheriting a rendition help someone who already has the source? |
| $M_{11}-M_{10}-M_{01}+M_{00}$ | At this budget and on this score scale, do the two inputs help more together than their separate gains predict? |

**The revealing outcome** is a positive first contrast alongside a practically negligible second one. The initial choice still matters even though the next creator gains little from seeing it directly. Specify the smallest meaningful gain before collection and require a narrow uncertainty interval before claiming negligible benefit. A null result with wide uncertainty settles nothing.

That pattern alone cannot tell us whether the words, melody or some other feature carried the effect. Compare independent renditions of the same work, then vary access to the suspected feature while holding the rest as steady as possible. If unrelated renditions work equally well, the useful contribution may be having any worked example.

### Did the transformation change which source was worth choosing?

Consider a hypothetical success rate on the same hidden briefs, using one fixed threshold and equal budgets for the second creators.

| Starting work | Source alone | Rendition alone |
|---|---:|---:|
| A | 60% | 65% |
| B | 40% | 80% |

A selector choosing for immediate use prefers A. A selector choosing what to give the first creator prefers B. The difference in gains is 35 percentage points in B’s favor. These numbers illustrate a rank reversal. They are invented, and they imply no cost advantage until the first stage is charged.

If every source benefits equally, the intermediate step may be useful but the original ranking still works. A reproducible reversal across unfamiliar creators and hidden briefs is more consequential. It means a selection rule that keeps only the best directly usable material can discard the most promising starting point **before it gets the chance to change**.

## What counts as improvement?

**Immediate quality and future usefulness can move in opposite directions.** Plot both for every first-stage work. Test whether a rendition with modest immediate appeal repeatedly helps later creators on unseen tasks. Report concentration too. A single exceptional recording and a source that reliably supports many creators imply different strategies.

**Charge for the intermediate.** The table above measures the advantage of inheriting work already done. In a separate comparison give the direct arm the entire two-stage budget. Include creation, handoff, search, licensing and evaluation in the accounting. If the advantage disappears, the intermediate may have moved work earlier. For repeated use, charge creation once across a declared number of independent tasks and compare with a direct arm allowed to reuse its own work too.

**Test the next generation.** A better second result is evidence of transfer. To ask whether the capacity to help others has itself improved, pass second outputs to fresh third creators on new hidden briefs. Compare with passing the first output directly, under equal total resources. Preserve randomized starting assignments and include failed branches. Score final collections once. Summing every descendant’s value would give shared ancestry and prolific copying undue credit.

## Measuring gain

Fix a budget $B$ for a group of interpreters, including their number, time, tools and attempts. Let $Y_x$ be what they make with access to $x$. Compare equally resourced groups given a matched alternative $b$ or the same brief with no supplied work.

$$
G_B(x;b)=\mathbb E[U(Y_x)]-\mathbb E[U(Y_b)].
$$

A brief without a source tests the value of having a starting point. A comparable work tests whether this particular starting point helps. Random assignment makes those comparisons possible without expecting one person to forget a source.

One possible collection score uses fixed listening purposes $k$, weights $w_k$ summing to one and independent ratings $q_k(y)$ between zero and one.

$$
U(Y)=\sum_k w_k \max_{y\in Y} q_k(y), \qquad U(\varnothing)=0.
$$

With two equally weighted purposes, one excellent interpretation scoring $(1,0)$ gives $U=0.5$. A second identical one adds nothing. A second scoring $(0,1)$ raises the score to one. This deliberately rewards breadth and ignores additional good performances serving the same purpose. Report individual ratings and unexpected uses alongside it. Fix the categories before scoring so a favorite outcome cannot define its own success.

**Separate choosing from scoring.** The maximum above describes the target with true ratings. With noisy ratings, one panel chooses the best available example per purpose and a fresh panel scores those exact choices. Average the second panel’s scores using the fixed weights. This estimates the performance of that selection procedure. It can miss the true best example. Keep the candidate count and panel sizes equal, and report repeated splits separately from independent replications.

Plot gain against description length at a fixed budget. An alternative dominates if it offers at least as much gain at no greater length, with at least one strict improvement. See [why the original efficiency ratio fails](NOTES.md#description-length).

## Selection and search

**Can taste anticipate reuse?** Ask independent selectors which unfamiliar works they enjoy and which they would develop. Collect choices before reasons. Deliberately include liked works passed over for development and less-liked works selected for it, plus both agreement groups. Within similar liking levels, test whether development choices predict downstream gain on held-out families. Mask those choices from creators. If there are too few disagreements, the two judgments cannot be separated reliably. Report sampling fractions and weight back to the original pool for population estimates.

**Can constraints help?** If every output allowed by a stricter brief is also allowed by a looser one, the best attainable score under the same objective cannot improve by restricting the set. A bounded creator may still find good options faster. Fix the source, vary only the required features at low, middle and high levels, and compare the fraction reaching a fixed quality threshold by a deadline. Test the middle against each end separately. Repeat with more time. A shrinking advantage would fit a search explanation. Changing the scoring rule between conditions would undermine that inference.

## What would explain forty years?

Start with comparable releases selected by year, format and initial reach **before** checking their descendants. Include works with no documented reuse. Track years to first reuse, independent branches, repeated reuse of one recording, and the range of later functions. Record gaps in credits, licensing access and promotion. A missing credit leaves ancestry uncertain.

The key comparison is whether independent reinterpretations keep appearing or most branches depend on one widely circulated recording. The latter would shift attention toward the performance and its distribution. Both processes can operate in the same family.

The broader question for teaching, talent scouting, AI and adaptive computation is whether a small example or representation changes what a larger system can find under the same budget. Test that transfer separately against a matched starting point. A finger snap, a useful idea and decades of cultural survival have different units, time horizons and causes. No result at one scale establishes the others.
