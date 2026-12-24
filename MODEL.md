# Can a work acquire the capacity to generate more work?

[Fine Day](README.md) · Proposed design, 24 December 2026

Imagine a singer who would never have recorded a particular refrain without a poem. A later producer could use that refrain without ever seeing the poem. Removing the poem **before recording** might change everything. Removing it **after recording** might change nothing.

A rendition may deliver the entire text. Withholding the page leaves the words available through the voice. The experiment manipulates access to artifacts. Which information they carry requires a separate check.

## Primary pilot

**Does passing on a rendition change the relative usefulness of two starting works?** Use unfamiliar, matched works $x$ and $b$ chosen before seeing outcomes. Repeat across work pairs. The historical examples motivate the design.

1. Randomly assign first creators to a work under a common brief and budget. Keep every attempt. Rate the immediate appeal of the work they produce separately.
2. Draw a second brief from a fixed set hidden from the first creators. For example, an intimate first interpretation might precede a task requiring collective movement. Balance the same second briefs across all four cells.
3. Within each brief, randomly assign fresh creators to one work and one form. Give them only the source or only a randomly allocated rendition. Equalize time, tools and attempts. Hide popularity, provenance and prior ratings. Record familiarity. Each assignment yields one final submission. Count missing handoffs and missing submissions as failures and report their frequencies.
4. **Primary outcome.** Before collection, fix a rubric and pass threshold for each brief. Independent judges unaware of assignment score how well the final submission serves that brief. A submission passes when its median rating meets the threshold. Each $M$ is the probability of passing, estimated by averaging these binary outcomes with equal weight per brief and equal weight per first-stage assignment within the rendition arm. Use balanced replication. Report uncertainty across work pairs and first creators, keeping repeated uses of one rendition together.

| Starting work | Source alone | Rendition alone | Change |
|---|---|---|---|
| $x$ | $M_{10}(x)$ | $M_{01}(x)$ | $D(x)=M_{01}(x)-M_{10}(x)$ |
| $b$ | $M_{10}(b)$ | $M_{01}(b)$ | $D(b)=M_{01}(b)-M_{10}(b)$ |

The subscripts mark access to a separate source and a rendition, respectively. The primary contrast is the difference in gains on the probability scale.

$$
\delta = [M_{01}(x)-M_{10}(x)]-[M_{01}(b)-M_{10}(b)].
$$

Report all four rates and both gains. If both renditions simply preserve the original success rates, the original advantage cancels. A positive contrast can also arise if $x$ loses 5 percentage points and $b$ loses 20. Both deteriorate even though $\delta$ is positive by 15 points. Conversely, equal gains of 20 points leave $\delta=0$ despite real improvement for both. Prespecify meaningful margins for each claim and inspect uncertainty and ceiling effects.

### Did the transformation change which source was worth choosing?

Take B as $x$ and A as $b$. Consider a hypothetical success rate on the same hidden briefs, using one fixed threshold and equal budgets for the second creators.

| Starting work | Source alone | Rendition alone |
|---|---:|---:|
| A | 60% | 65% |
| B | 40% | 80% |

A selector choosing for immediate use prefers A. A selector choosing what to give the first creator prefers B. The difference in gains is 35 percentage points in B’s favor. These numbers illustrate a rank reversal. They are invented, and they imply no cost advantage until the first stage is charged.

If every source benefits equally, the intermediate step may be useful but the original ranking still works. A reproducible reversal across unfamiliar creators and hidden briefs is more consequential. It means a selection rule that keeps only the best directly usable material can discard the most promising starting point **before it gets the chance to change**.

## What did the rendition add?

**Record what survived.** For every source–rendition pair, record the fraction of source words retained, how much independent listeners can recover, whether a melodic figure recurs, and whether the same recorded sound was reused. Mark unavailable evidence as unknown and features absent from the source as inapplicable. A written text has no vocal take. Preserve separate measurements rather than collapsing them into a single similarity score.

**Test a rival explanation.** A rendition could help because it supplies the same words in a more convenient form. Have fresh creators receive either the rendition or a neutral reading of the same retained text, matched on medium, intelligibility, duration and access budget where feasible. Randomize access and score the same hidden briefs. If a neutral reading does just as well within a prespecified margin, the case for a benefit specific to the artistic treatment weakens. A difference still bundles several performance features. Vary one feature at a time to attribute the effect more narrowly. Retention is an outcome of the first stage, so matching on it after the fact alone cannot isolate causation.

### Optional access conditions

Add a brief-only arm $M_{00}$ and a source-plus-rendition arm $M_{11}$ only if the question concerns access to both artifacts. Use the same pass criterion.

| Contrast | What it can tell us |
|---|---|
| $M_{01}(x)-M_{01}(b)$ | Which rendition group performed better? A copied source advantage could explain the entire difference. |
| $M_{11}-M_{01}$ | Does an extra source copy help? A small effect can mean redundancy. |
| $M_{11}-M_{10}$ | Does adding a rendition help someone already holding the source? |
| $M_{11}-M_{10}-M_{01}+M_{00}$ | Do joint gains exceed the sum of separate gains on this scale? |

## What counts as improvement?

**Immediate quality and future usefulness can move in opposite directions.** Plot both for every first-stage work. Test whether a rendition with modest immediate appeal repeatedly helps later creators on unseen tasks. Report concentration too. A single exceptional recording and a source that reliably supports many creators imply different strategies.

**Charge for the intermediate.** The pilot measures the advantage of inheriting work already done. In a separate comparison give the direct arm the entire two-stage budget. Include creation, handoff, search, licensing and evaluation in the accounting. If the advantage disappears, the intermediate may have moved work earlier. For repeated use, charge creation once across a declared number of independent tasks and compare with a direct arm allowed to reuse its own work too.

**Test the next generation.** A better second result is evidence of transfer. To ask whether the capacity to help others has itself improved, pass second outputs to fresh third creators on new hidden briefs. Compare with passing the first output directly, under equal total resources. Preserve randomized starting assignments and include failed branches. Score final collections once. Summing every descendant’s value would give shared ancestry and prolific copying undue credit.

## Secondary outcome for collections

The pilot scores a single submission against one assigned brief. The following measure asks a separate question about breadth across a collection. It never enters the primary table.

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

The broader question for teaching, talent scouting, AI and adaptive computation is whether a small example or representation changes what a larger system can find under the same budget. Test that transfer separately against a matched starting point. No result at one scale establishes the others.
