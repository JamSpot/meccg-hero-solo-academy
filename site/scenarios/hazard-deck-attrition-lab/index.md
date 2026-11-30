---
layout: page
title: Hazard Deck Attrition — Creature Pressure Across a Scoring Game
permalink: /scenarios/hazard-deck-attrition-lab/
---

# Hazard Deck Attrition — Creature Pressure Across a Scoring Game

**This lab explains why the fixed 30-card Hazard deck changes as a full scoring game progresses.** It connects the deck list, the solo draw formula, the Moria route and the second-Hero-deck-exhaustion objective.

The important distinction is between the Academy's **Book mission** and the **full scoring game**:

- In the Book mission, the Academy keeps defeated non-unique creatures in the Hazard discard so they can return when the Hazard deck is recycled. This is a scenario choice that preserves the teaching deck.
- In the full scoring game, a creature whose attack is defeated normally goes to the Hero player's marshalling-point pile. It is no longer available when the Hazard discard is recycled. That earns kill MPs, but permanently reduces the creature pool.

This is a consequence of normal scoring play, not a reason to change the 30-card list.

## 1. Lock the starting Hazard deck

The active Challenge Deck C-derived Hazard list contains:

| Card group | Cards | Copies |
|---|---|---:|
| Creatures | Cave Worm, Giant Spiders, Lesser Spiders, Neeker-breekers, Wargs, Watcher in the Water | **16** |
| Non-creature Hazards | Despair of the Heart, Full of Froth and Rage, River, Seized by Terror, Twilight, Wake of War | **14** |
| **Total** | | **30** |

That is **53.3% creatures and 46.7% non-creature Hazards** at the start.

For the Rivendell → Moria route, the route-exposure audit identifies all 16 creature copies as potential legal candidates, subject to each card's key, target and timing. Moria's normal Hazard draw is 3, so the solo procedure draws **2 + (2 × 3) = 8 cards**. The five-Dwarf company's base Hazard Limit is **5**.

Keep these three values separate:

- **8 cards drawn** from the Hazard deck;
- **5 limit-counting Hazard plays** normally available to the five-Dwarf company;
- **4 Orc strikes at 7 prowess** from Moria's automatic attack, but only if the company enters the site.

The automatic attack is a Site Phase encounter, not one of the five Hazard plays.

## 2. Why the creature count falls in a scoring game

Under the current Council of Elrond rules, a creature attack is defeated only when at least one strike was assigned and every assigned strike was defeated. A defeated creature is placed in the defending player's marshalling-point pile (subject to the specific rules for the card); an attack that is not defeated leaves the creature discarded instead.

The Academy's supplementary solo procedure recycles the Hazard discard when the Hazard deck is exhausted. It does not recycle cards already placed in the Hero MP pile.

So, after a fresh Hazard-deck shuffle, if **k creature cards have been defeated and removed**, and no other cards have been added or removed:

- remaining deck size = **30 − k**;
- remaining creatures = **16 − k**;
- non-creature Hazards = **14**.

The non-creature cards become a larger proportion of a smaller deck. The Hazard deck gradually shifts from a creature-heavy opening mix towards event pressure.

## 3. Worked Moria attrition table

The table models a fresh shuffle at the start of a new Hazard-deck cycle. It assumes all 14 non-creature cards remain, all defeated creatures have been removed, and the next company makes an eight-card Moria solo draw.

| Creature cards defeated | Deck remaining | Creatures remaining | Creature share | Expected creatures in 8 cards | Chance of 5+ creatures in 8 |
|---:|---:|---:|---:|---:|---:|
| 0 | 30 | 16 | 53.3% | **4.27** | **42.6%** |
| 4 | 26 | 12 | 46.2% | **3.69** | **24.6%** |
| 8 | 22 | 8 | 36.4% | **2.91** | **7.2%** |
| 12 | 18 | 4 | 22.2% | **1.78** | **0%** |

The final column is the chance that the eight-card draw contains enough creature cards to fill all five ordinary Hazard Limit slots with creatures. It does **not** mean that five creatures would always be the most disadvantageous legal play; an event or a mixed sequence may be worse for the actual company.

### What the table tells us

- At the start, a five-creature Moria draw is a realistic possibility: **42.6%**.
- After eight creature cards have been defeated, that falls to **7.2%**.
- After twelve have been defeated, only four creatures remain, so a draw cannot contain five.
- The Hazard deck does not become harmless. Its remaining non-creature cards occupy an increasing share of every fresh shuffle.

The Hero player is earning kill MPs as this happens. The Hazard side is losing some of its repeated creature pressure. Both are part of the scoring game's natural feedback loop.

## 4. Event pressure rises as creatures leave

Despair of the Heart is a useful example because the fixed deck contains three copies. On the Moria route, the starting Dwarves are eligible non-Wizard targets. The following figures show the chance of seeing at least one Despair in a fresh eight-card draw, assuming all three copies remain in the Hazard deck.

| Creature cards defeated | Hazard deck size | Chance of at least one Despair in 8 |
|---:|---:|---:|
| 0 | 30 | **62.1%** |
| 4 | 26 | **68.6%** |
| 8 | 22 | **76.4%** |
| 12 | 18 | **85.3%** |

This does not mean every Despair should automatically be played. Check the target, the one-per-character restriction, existing corruption points and the company's likely exposure to wounds. A Despair on a Book bearer can be particularly dangerous because a wound to another member of that company can trigger the bearer's corruption check.

Other non-creature cards remain conditional:

- **River** needs a legal site target and can be cancelled by a Ranger who is able to tap at the required time.
- **Full of Froth and Rage** needs a Spider or Animal attack to support.
- **Wake of War** modifies eligible Wolf, Spider and Animal attacks; the extra Wolf bonus requires Doors of Night.
- **Twilight** needs an Environment target. The locked Hero main deck has no Environment in play by default.
- **Seized by Terror** needs an eligible non-Wizard character and a Shadow-land or Dark-domain in the site path; a Shadow-hold site is not enough.

The route therefore remains important after the deck has become event-heavy. A card can be present in the Hazard deck but still be unusable on the current route.

## 5. Do not apply this attrition to the three-game Book baseline

The first three controlled Moria tests are a **mission-learning protocol**, not full scoring games. Their special creature-discard treatment is deliberately different.

| Mode | When a creature attack is defeated | When the Hazard deck is recycled |
|---|---|---|
| Book mission | Non-unique defeated creatures follow the Academy mission procedure and return via the Hazard discard | The teaching mix is substantially preserved |
| Full scoring trial | Defeated creatures that award kill MPs go to the Hero MP pile and are removed from the Hazard cycle | Only eligible cards in the Hazard discard return |

Do not mix the two procedures. If you use scoring-mode creature removal during the controlled Book tests, later draws will not be comparable to the stated baseline. If you return scored creatures to the Hazard deck in the full scoring trial, you erase the intended kill-MP and attrition effect.

## 6. Practice exercise — the eighth creature

Assume the Hero side has defeated eight creature cards during a full scoring game. The Hazard deck has just been exhausted and its eligible discard is being shuffled into a fresh deck.

1. How many cards are in the new Hazard deck?
2. How many creatures and non-creature Hazards remain?
3. What is the expected number of creatures in the next eight-card Moria draw?
4. What is the chance of drawing five or more creatures?
5. What is the chance of seeing at least one of the three Despair of the Heart copies?
6. Does the five-card Hazard Limit change because the Hazard deck has fewer creatures?
7. Should the Hazard side automatically play every creature it draws?

### Before checking the answer

Write down the distinction between **draw size**, **Hazard Limit** and **site automatic attack**. Also explain why a lower creature count does not mean that every remaining event is legal or useful.

[Open the separate model answer]({{ '/scenarios/hazard-deck-attrition-lab/answer-key/' | relative_url }}).

## 7. Model answer — key calculations

After eight defeated creature cards:

- Deck size: **30 − 8 = 22**.
- Creatures: **16 − 8 = 8**.
- Non-creature Hazards: **14**.
- Expected creatures in an eight-card draw: **8 × 8/22 = 2.91**.
- Chance of at least five creatures: **7.2%**.
- Chance of at least one Despair: **76.4%**.

The five-Dwarf company's base Hazard Limit is still **5**. It is determined by company size at the start of its Movement/Hazard Phase, not by the number of creatures remaining in the Hazard deck. Moria's automatic attack is still four Orc strikes at 7 prowess if the company enters.

The Hazard side should choose the most disadvantageous **legal** combination from the cards actually drawn. Five creatures are not automatically better than a damaging event plus the best available attacks.

## 8. What this means for the fixed decks

**Hero deck:** keep the 36-card Gandalf adaptation unchanged. This lab does not show a Hero-deck weakness; it explains how the normal scoring objective rewards successful creature defeats while changing future Hazard composition.

**Hazard deck:** keep the 30-card list unchanged for the first three controlled Book tests. Its 16/14 mix is a starting composition, not a promise that the same creature/event ratio will persist throughout a full scoring game.

**Route planning:** the first Moria expedition has the broadest creature menu in this campaign. Later routes to Goblin-gate and Blue Mountain have different creature legality, and the Wind Throne route makes Seized by Terror relevant. Reassess the actual cards in the Hazard deck after each cycle rather than assuming every route sees the original 16-creature pool.

**Playtesting:** record how many creatures actually reach the Hero MP pile, how many remain in the Hazard discard, and how many Hazard cycles occur. That evidence is more useful than changing the deck because one late-game draw felt quiet.

## Sources and rules status

- [The Wizards — official solitaire rules](https://meccg.com/rules/by-expansion/the-wizards/) — separate Hazard deck, five-card hand, the 2 + twice normal Hazard draw formula, most-disadvantageous legal play, and the Doors of Night exception.
- [The Lidless Eye — official solitaire rules](https://meccg.com/rules/by-expansion/the-lidless-eye/) — repeats the solitaire procedure and states the second-exhaustion scoring objective.
- [Council of Elrond Official Game Rules](https://councilofelrond.org/rules/) — current creature-defeat, marshalling-point and Hazard Limit rules.
- [My Solo Rules](https://meccg.wordpress.com/my-solo-rules/) — the supplementary procedure used by this Academy for unplayed-Hazard discards and Hazard-deck recycling.
- [Hazard Deck Construction]({{ '/decks/hazard-deck/' | relative_url }}) — exact 30-card baseline.
- [Full Solo Scoring Trial]({{ '/scenarios/full-solo-scoring-trial/' | relative_url }}) — the complete second-exhaustion scoring objective.

---

[Return to the Practice Scenarios]({{ '/scenarios/' | relative_url }}) · [Review the Hazard Deck]({{ '/decks/hazard-deck/' | relative_url }}) · [Continue to the Full Solo Scoring Trial]({{ '/scenarios/full-solo-scoring-trial/' | relative_url }})
