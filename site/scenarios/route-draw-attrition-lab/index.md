---
layout: page
title: Route Draw & Hazard Attrition Lab
permalink: /scenarios/route-draw-attrition-lab/
---

# Route Draw & Hazard Attrition Lab

**This lab connects the free-movement decision to the changing composition of the Hazard deck.** It answers three practical questions:

1. How many Hazard cards does each route actually draw?
2. How does the chance of seeing creatures change as defeated creature cards leave the Hazard cycle?
3. When is a Haven recovery stop worth the extra Hazard draw?

Use it after the Book of Mazarbul campaign walkthrough and the [Hazard Deck Attrition Lab]({{ '/scenarios/hazard-deck-attrition-lab/' | relative_url }}). The active Hero and Hazard lists stay unchanged.

## 1. Keep three numbers separate

For the five-Dwarf starting company, the base Hazard Limit is five. The number drawn is calculated separately.

| Site / movement | Normal Hazard draw used | Solo Hazard draw |
|---|---:|---:|
| Move to Moria | 3 (Moria is the destination) | **8** |
| Move to Goblin-gate | 2 (Goblin-gate is the destination) | **6** |
| Move to Blue Mountain Dwarf-hold | 1 (Blue Mountain is the destination) | **4** |
| Move from Moria to Rivendell | 3 (Moria is the site of origin because Rivendell is a Haven) | **8** |

The Academy's printed-solo-rule calculation is:

**Solo Hazard draw = 2 + (2 × normal Hazard draw)**

The five-Dwarf base Hazard Limit remains **5** in every row. It does not become eight at Moria or six at Goblin-gate. It is fixed for that company's Movement/Hazard Phase, even if a character is eliminated during the phase.

The Hero player makes a separate draw from the 36-card Hero play deck using the lighter site-card number. Those Hero cards do not come from the Hazard deck.

Sources: [The Wizards — Solitaire Rules](https://meccg.com/rules/by-expansion/the-wizards/) and [Council of Elrond Official Rules] (https://councilofelrond.org/rules/).

## 2. The fixed Hazard deck

The active 30-card list starts with:

- **16 creatures:** Cave Worm ×3, Giant Spiders ×3, Lesser Spiders ×3, Neeker-breekers ×2, Wargs ×2, Watcher in the Water ×3.
- **14 non-creatures:** Despair of the Heart ×3, Full of Froth and Rage ×3, River ×2, Seized by Terror ×2, Twilight ×2, Wake of War ×2.

The table below models a fresh shuffle after zero, four, eight or twelve creature cards have been defeated and removed from the Hazard cycle in a full scoring game. The model assumes all 14 non-creature cards remain in the Hazard cycle and that the stated number of defeated creatures has been moved to the Hero MP pile. The number of creatures defeated is not necessarily the same as the number of kill MPs earned, because individual creatures can have different printed kill-MP values.

This is a **fresh-shuffle snapshot**, not a prediction of the next two turns in a live game. If the Hazard deck has not been exhausted, the next draw comes from the remaining draw pile; cards already drawn are in the discard, and defeated creatures are in the Hero MP pile. The exact next hand therefore depends on the cards in the previous draw.

## 3. What each route draw can contain

Each cell gives the expected number of creature cards in a fresh draw, followed by the probability of drawing at least five creature cards.

| Creatures defeated | Fresh Hazard cycle | 4-card draw (Blue Mountain) | 6-card draw (Goblin-gate) | 8-card draw (Moria) |
|---:|---:|---:|---:|---:|
| 0 | 16 creatures / 30 cards | **2.13** · 0% | **3.20** · 11.6% | **4.27** · 42.6% |
| 4 | 12 / 26 | **1.85** · 0% | **2.77** · 5.2% | **3.69** · 24.6% |
| 8 | 8 / 22 | **1.45** · 0% | **2.18** · 1.1% | **2.91** · 7.2% |
| 12 | 4 / 18 | **0.89** · 0% | **1.33** · 0% | **1.78** · 0% |

The first number is the mathematical average, not a promise about a particular draw. The percentage is the chance that the draw contains at least five creature cards of any kind.

**Important:** five creature cards in the draw is not the same as five legal Hazard plays. A creature still needs a legal key, target and timing; the company may also be protected by card effects. The five-card Hazard Limit is a ceiling on plays, not a requirement to play five.

A four-card draw cannot contain five creatures, but four legal Hazards can still fill four of the five available slots. Do not interpret the zero in the table as a safe or empty phase.

## 4. Creature pressure falls, but event pressure can rise

The three Despair of the Heart copies are non-creature Hazards. If all three remain in the Hazard cycle, their chance of appearing in a fresh draw rises as defeated creatures are removed:

| Creatures defeated | 4-card draw | 6-card draw | 8-card draw |
|---:|---:|---:|---:|
| 0 | 36.0% | 50.1% | 62.1% |
| 4 | 40.8% | 56.2% | 68.6% |
| 8 | 47.0% | 63.6% | 76.4% |
| 12 | 55.4% | 73.0% | 85.3% |

This is a conditional model: it assumes all three Despair copies are still in the draw cycle. A Despair that has been played and remains attached to a character is not in the Hazard deck; a copy otherwise removed from the cycle must also be subtracted before recalculating.

The tactical lesson is not that late-game draws are automatically easier. They contain fewer creatures on average, but the remaining non-creature Hazards make up a larger share of the smaller deck. Corruption pressure, River, Seized by Terror and attack-support events can still disrupt a company even when the creature count has fallen.

## 5. Route comparison: Moria to Blue Mountain Dwarf-hold

The direct route Redhorn Gate → Hollin → Rhudaur → Arthedain → Númeriador contains **five regions**. It is not legal as one normal Region Movement. Use a waypoint and compare what each choice costs.

### Route A — avoid a Haven stop via Goblin-gate

| Leg | Region sequence | Normal Hazard draw | Solo Hazard draw |
|---|---|---:|---:|
| Moria → Goblin-gate | Redhorn Gate → Hollin → Rhudaur → High Pass | 2 | **6** |
| Goblin-gate → Blue Mountain | High Pass → Rhudaur → Arthedain → Númeriador | 1 | **4** |
| **Total** | Two separate Movement/Hazard Phases | | **10** |

Both legs are four-region Region Movement routes, subject to checking every adjacency on the physical Region cards. The site paths are all Wilderness. Goblin-gate is a waypoint even if you decline to enter it.

If you **enter** Goblin-gate, face its automatic attack of three Orc strikes at prowess 6. If you decline to enter, you avoid that automatic attack, but cannot play a site Resource or take another Site Phase action there. You remain at Goblin-gate and may move on a later turn.

If Gollum is actually in hand, Goblin-gate may be an objective as well as a waypoint. If Gollum is not in hand, do not enter merely because the site is on the route.

### Route B — recover at Rivendell

| Leg | Region sequence | Normal Hazard draw | Solo Hazard draw |
|---|---|---:|---:|
| Moria → Rivendell | Redhorn Gate → Hollin → Rhudaur | 3 (use Moria, the origin) | **8** |
| Rivendell → Blue Mountain | Rhudaur → Arthedain → Númeriador | 1 (Blue Mountain is the destination) | **4** |
| **Total** | Two separate Movement/Hazard Phases | | **12** |

Rivendell is a Haven. The company can use the next Untap Phase there to heal eligible wounded characters before choosing its next movement. The recovery is valuable, but the Moria-to-Haven leg still uses Moria's 3-card normal Hazard number, producing an eight-card solo draw.

### What the comparison does — and does not — prove

| Consideration | Via Goblin-gate | Via Rivendell |
|---|---|---|
| Movement/Hazard Phases | 2 | 2 |
| Total solo Hazard cards in the worked route | **10** | **12** |
| Haven recovery before the next leg | No | **Yes** |
| Optional site automatic attack | Goblin-gate: 3 Orc strikes at 6 if entered | No automatic attack at Rivendell |
| Site Phase if you decline entry | No site actions at Goblin-gate | Rivendell is a Haven recovery stop |
| Region-type exposure | Four Wilderness regions on each leg | Three Wilderness regions on each leg |

The Goblin-gate route draws two fewer Hazard cards in this worked comparison, but it is not automatically the safer route. The named regions differ, and named-region creature keys must be checked against the actual Hazard cards. The Haven route spends two more Hazard draws to gain a recovery opportunity. Choose from the company's actual wounds, taps, defensive cards, objective in hand and next-turn plan.

For the exact movement and site-card route references, see [Moria → Blue Mountain Dwarf-hold]({{ '/routes/moria-blue-mountain/' | relative_url }}), [Blue Mountain Dwarf-hold → Rivendell]({{ '/routes/blue-mountain-rivendell/' | relative_url }}), and the [Expedition Planner]({{ '/routes/expedition-planner/' | relative_url }}).

## 6. What this means for the two decks

### Hero deck

- Keep Book of Mazarbûl as the first mission objective; do not assume it will be in the opening hand.
- Treat Gollum as a reason to consider entering Goblin-gate only when the card is actually available and the company can face the site's attack.
- At Blue Mountain, storage is an Organization Phase action on the following turn, after the bearer's corruption check. Arrival during the Movement/Hazard Phase does not let you store the Book immediately.
- If the company is damaged, a Haven stop may be worth more than saving two Hazard draws.

### Hazard deck

- Keep the 30-card list locked for the baseline games.
- In scoring mode, record each creature attack actually defeated and moved to the Hero MP pile. Do not count a creature as removed merely because it was drawn or played.
- Reassess the current draw pile and discard pile; do not use a fresh-shuffle probability table as if it described a live partial deck.
- As the creature pool shrinks, continue checking event targets and conditions. A late-game draw with fewer creatures can still contain meaningful disruption.

## 7. Practice — answer before opening the key

1. A five-Dwarf company moves to Moria with a fresh Hazard deck. How many cards are drawn, what is its base Hazard Limit, and what is the expected number of creatures in the draw?
2. On a fresh shuffle after eight creature cards have been defeated and removed from the cycle, what is the expected number of creatures in a six-card Goblin-gate draw? What is the chance of at least five creature cards?
3. After twelve creature cards have been defeated and removed, what is the chance of seeing at least one Despair in a fresh four-card Blue Mountain draw, assuming all three Despairs remain in the cycle?
4. Why is Moria → Blue Mountain not legal as one normal Region Movement? Name two legal two-leg plans.
5. The company is badly wounded. Is saving two Hazard draws automatically better than recovering at Rivendell? Explain the trade-off.
6. If the first route leg draws and discards six cards but does not exhaust the Hazard deck, can you use the fresh-shuffle table as the exact prediction for the second leg? Why not?

Record your answers, then use the [separate model answer]({{ '/scenarios/route-draw-attrition-lab/answer-key/' | relative_url }}) to check the calculations and route reasoning.

## Sources and assumptions

- [The Wizards — Solitaire Rules](https://meccg.com/rules/by-expansion/the-wizards/) — five-card hand, separate Hazard deck, 2 + twice the normal Hazard draw, and most-disadvantageous legal Hazard play.
- [Council of Elrond Official Rules](https://councilofelrond.org/rules/) — current movement legality, site paths, Hazard Limit and combat procedure.
- [My Solo Rules](https://meccg.wordpress.com/my-solo-rules/) — the supplementary discard/recycle convention adopted by this Academy.
- [Hazard Deck Construction]({{ '/decks/hazard-deck/' | relative_url }}) — exact 30-card list and the difference between the Book mission and full scoring mode.
- [Free / Player-Directed Movement]({{ '/reference/free-movement/' | relative_url }}) — legal movement types and route exposure.

The probability tables use a hypergeometric draw without replacement from a fresh shuffled deck. They are explanatory calculations, not a new game rule and not a substitute for tracking the physical Hazard deck during play.
