# T²-Cache: Selective Procedural Memory Intervention for Search Agents

**When should a search agent ignore a retrieved procedure?** A card can match the topic of a question yet suggest a search strategy that leads the agent away from a correct answer. T²-Cache learns when to use a card by comparing how the same agent performs with and without it.

![Paired offline trajectories train a selector that can admit one candidate or abstain at inference.](t2_pipeline.png)

## From paired runs to a decision

For each frozen agent checkpoint, matched runs provide two training signals. One head estimates the change in utility. The other estimates the risk of harm from adding the card.

At inference, the selector scores the five retrieved candidates. It admits at most one card that meets both thresholds. If none qualifies, the agent proceeds without memory. This decision requires no extra search rollouts at test time.

## Multi-hop question answering

Macro EM is the mean exact-match percentage across HotpotQA, 2Wiki, MuSiQue and Bamboogle. Coverage measures how often the agent receives a card. Union harm counts the share of those interventions that trigger at least one adverse event. Results average three decoding seeds.

| Search-R1 | Method | Macro EM ↑ | Coverage | Union harm ↓ |
|:--|:--|--:|--:|--:|
| 3B | No memory | 25.1% | 0% | N/A |
| 3B | Contextual Risk | 30.7% | 48.4% | 3.0% |
| 3B | **T²-Cache** | **32.0%** | 48.9% | **2.4%** |
| 7B | No memory | 32.5% | 0% | N/A |
| 7B | Contextual Risk | 36.1% | 47.4% | 2.8% |
| 7B | **T²-Cache** | **38.1%** | 48.1% | **2.1%** |

Contextual Risk and T²-Cache see the same candidate cards. At similar coverage, T²-Cache reduces union harm by 0.6 percentage points on 3B and 0.7 points on 7B.

## What changes as the memory bank grows?

Larger banks make it easier to retrieve a helpful procedure. They also produce more shortlists that contain a mix of helpful and harmful candidates. Beyond 5,300 cards, retrieval and selection latency continues to rise while accuracy gains narrow.

<img src="bank_scaling_col.png" width="680" alt="Accuracy, candidate quality and latency as the memory bank grows from 100 to 20,000 cards">
