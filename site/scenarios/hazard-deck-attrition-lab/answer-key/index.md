---
layout: page
title: Hazard Deck Attrition — Model Answer
permalink: /scenarios/hazard-deck-attrition-lab/answer-key/
---

# Hazard Deck Attrition — Model Answer

[Return to the exercise]({{ '/scenarios/hazard-deck-attrition-lab/' | relative_url }})

## The eighth-creature scenario

Eight creature cards have been defeated during a full scoring game. The Hazard deck has just been exhausted, and the eligible Hazard discard is being shuffled into a fresh deck.

The original deck has 30 cards: 16 creatures and 14 non-creature Hazards.

### 1. New deck size

30 − 8 defeated creatures = **22 cards**.

### 2. Remaining card mix

- Creatures: 16 − 8 = **8**.
- Non-creature Hazards: **14**.
- Total: 8 + 14 = **22**.

The new mix is 36.4% creatures and 63.6% non-creature Hazards.

### 3. Expected creatures in the next eight-card Moria draw

The expected number is:

**8 × (8 / 22) = 2.91 creature cards.**

This is an average over many equivalent fresh-shuffle draws, not a promise that any individual draw contains two or three creatures.

### 4. Chance of at least five creatures

The Hazard Limit for the five-Dwarf company is five. The probability that an eight-card draw contains at least five of the eight remaining creatures is:

**7.2%** (hypergeometric distribution, without replacement).

The exact probability is the sum of the probabilities of drawing 5, 6, 7 or 8 creatures from a 22-card deck containing 8 creatures and 14 non-creatures.

### 5. Chance of at least one Despair of the Heart

All three copies are assumed to remain in the 22-card deck. The chance of seeing at least one in eight cards is:

**1 − C(19, 8) / C(22, 8) = 76.4%.**

This is only a chance of drawing the card. It still needs an eligible target and must be played at a legal time. The Hazard side should assess the bearer, corruption points, one-per-character restriction and the company's likely exposure to wounds.

### 6. Does the Hazard Limit change?

No. The base Hazard Limit is fixed from the company size at the beginning of that company's Movement/Hazard Phase. The five starting Dwarves still have a base limit of **5**.

The smaller Hazard deck does not reduce the company's limit. Nor does it increase the limit if a large number of events remain.

### 7. Should every drawn creature be played?

No. The Hazard side must choose the most disadvantageous **legal** combination from the cards actually drawn, within the Hazard Limit.

A creature may be route-inactive, may lack a valid target, or may be less damaging than a legal event. Conversely, a creature supported by Full of Froth and Rage or Wake of War may be more dangerous than it first appears. Check the actual company, route, timing and card text.

## Full table

The following figures assume a fresh Hazard-deck shuffle after the stated number of creature cards have been defeated. All 14 non-creature cards remain in the deck.

| Creature cards defeated | Deck size | Creatures left | Creature share | Expected creatures in 8 | Chance of 5+ creatures | Chance of at least one Despair |
|---:|---:|---:|---:|---:|---:|---:|
| 0 | 30 | 16 | 53.3% | 4.27 | 42.6% | 62.1% |
| 4 | 26 | 12 | 46.2% | 3.69 | 24.6% | 68.6% |
| 8 | 22 | 8 | 36.4% | 2.91 | 7.2% | 76.4% |
| 12 | 18 | 4 | 22.2% | 1.78 | 0% | 85.3% |

## The key lesson

The Hazard deck becomes less creature-heavy as the Hero player defeats creatures for kill MPs. That is a reward for successful combat, but it does not make later expeditions safe. The 14 non-creature Hazards become a larger share of the remaining deck, and cards such as Despair of the Heart can become more likely to appear in a fresh draw.

Do not apply this attrition table to the Academy's controlled Book mission, where defeated non-unique creatures follow the separate teaching procedure and return through the Hazard discard. Use it for the full scoring game, where the normal kill-MP rules apply.

[Return to Hazard Deck Attrition — the exercise]({{ '/scenarios/hazard-deck-attrition-lab/' | relative_url }}) · [Open the Full Solo Scoring Trial]({{ '/scenarios/full-solo-scoring-trial/' | relative_url }})
