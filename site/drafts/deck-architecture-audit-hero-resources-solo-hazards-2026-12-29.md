# Deck Architecture Audit — Hero Resources, Characters and Solo Hazards

**Status:** research and construction draft. This is an audit framework, not a replacement card list.
**Scope:** conventional Hero/Wizard solo play only. No Minion Arda material and no proxies.

## Why this audit is necessary

The Academy's current teaching baseline uses three physical piles:

- a 36-card Hero play deck;
- a separate 30-card Hazard deck;
- a 15-card Hero Location deck.

That is a useful declared solo teaching format, but it must not be described as a normal tournament-constructed Wizard play deck. Under the current Council of Elrond consolidated rules, a standard play deck contains 30–50 Resources, an equal number of Hazards, up to 10 non-avatar characters, and up to three avatars (with the stated avatar-combination restriction). Its Hazard portion must include at least 12 creatures, subject to the listed half-creature exceptions.

The solo format deliberately separates the Hazard cards into their own draw pile and uses a scenario-specific draw procedure. Therefore, the Academy must label its 36/30/15 setup as a **custom solo teaching configuration**, not imply that the 36-card Hero pile alone satisfies standard constructed-deck requirements.

Rules reference: https://councilofelrond.org/rules/ (Deck Construction, sections 1.3–1.6; current page states last update 7 February 2026).

## 1. Keep the three piles distinct

| Physical pile | Baseline | What belongs in it | What it is not |
|---|---:|---|---|
| Hero play deck | 36 | 30 Hero Resources, five non-avatar characters, one declared Wizard avatar | Not a tournament-legal complete play deck by itself |
| Solo Hazard deck | 30 | Hazard cards selected to pressure the Hero deck and planned routes | Not shuffled into the Hero draw pile |
| Hero Location deck | 15 | Hero site cards used to select and reveal destinations | Not a random draw pile |

The current teaching setup's 36-card composition should be preserved until the card-by-card list is checked. Do not infer the identity of the 30 Resources or five characters from this summary alone.

Sleeve colours are a practical safeguard: one colour for the Hero play deck, one for Hazards and one for Locations. This is not a game rule. Keep any starting characters or items outside the shuffled piles only where the scenario's setup explicitly says to do so.

## 2. Hero deck audit: test access, not just card count

A deck can have the right number of cards and still fail its objective because the key Resource is inaccessible, the company cannot meet its play conditions, or the required site is too dangerous.

For every Resource in the 30-card Hero portion, record:

1. **Role:** objective, playable item, ally, support event, protection, movement aid, recovery or contingency.
2. **Site requirement:** the site type and any specific site restriction.
3. **Company requirement:** character skill, race, alignment, prowess, mind or other condition.
4. **Timing:** organization, movement/hazard, site phase, end-of-turn or continuous effect.
5. **Access:** number of copies and whether the card can be retrieved, recycled or searched for under the chosen rules.
6. **Failure mode:** what happens if the card is drawn too early, too late or without its supporting card.

For each objective Resource, record whether the test game:
- began with it in the opening five;
- drew it before reaching its target site;
- drew it after the company had passed the useful site;
- never saw it;
- saw it but could not legally play it.

Do not label a singleton objective unreliable from one game. Use the same opening and draw procedure over several trials before changing the list. Keep the actual card order and result sheet so the test can be repeated.

### Opening-hand probability example

If the Hero play deck has 36 cards and contains one specific objective, the probability that it appears in an unbiased five-card opening hand is 5/36 (about 13.9%). The chance of seeing it among the first seven distinct cards is 7/36 (about 19.4%), assuming no mulligan, search, replacement or reshuffle effects. This is a baseline probability, not a prediction that a particular game will draw it.

## 3. Hazard deck audit: route fit and target fit are separate

The independent solo guidance explicitly recommends tailoring the Hazard deck to the Resource and Location decks. It gives the example that a company travelling mainly through Wilderness should face a Hazard deck with a strong proportion of creatures keyed to Wilderness; a Ring-focused objective calls for relevant Ring hazards and corruption pressure.

Reference: https://meccg.wordpress.com/my-solo-rules/ (Hazard Deck section).

For every Hazard, create one row with these fields:

| Field | Question |
|---|---|
| Card name / manifestation | Which exact physical card is being tested? |
| Creature or non-creature | Does it count toward the creature requirement in the ruleset being used? |
| Key | Which region types, named regions or site types allow it to be played? |
| Target | Does it require a character, item, ally, attack, environment or other card already in play? |
| Timing | Can it be played during this movement/hazard phase? |
| Hazard Limit | How many limit slots does it consume? |
| Route coverage | Which planned journeys make it live? |
| Objective relevance | Does it threaten the Hero's actual goal or merely add generic pressure? |
| Test result | Drawn / legal / played / effective / stranded in hand |

Do not count a card as route-live just because its icon resembles a region on a map. Check the exact key and the actual site path declared for that movement. Likewise, a support event that modifies a Spider, Wolf or Animal attack is not a standalone attack: its target and timing conditions must exist.

A card can be:
- **route-inactive:** its key is not met on this journey;
- **target-inactive:** the key is met but no eligible target exists;
- **temporarily unavailable:** a timing or play condition is not met;
- **legal but not selected:** another legal combination is more disadvantageous;
- **effective:** it was legally played and changed the company's position.

These categories prevent a misleading conclusion that every unplayed Hazard is a bad card.

## 4. What the solo draw procedure changes

The solo rules described by the independent scenario author use a five-card Hero hand and a Hazard draw of two plus twice the normal Hazard draw for the destination. Unplayed cards from that Hazard hand are discarded at the end of the phase, and the Hazard deck is reshuffled from its discard pile when exhausted. That author also distinguishes scenarios where defeated creatures are scored from scenarios where non-unique creatures return to the cycle.

Reference: https://meccg.wordpress.com/my-solo-rules/

The Academy should keep this procedure in a clearly named **solo ruleset contract**. It is not the same as the multiplayer eight-card hand reset or the standard opponent's Hazard-play sequence. Any teaching lesson that uses this procedure must state it at the top and must not silently mix in a different community variant.

The Hazard draw and Hazard Limit are still different quantities:
- the solo multiplier determines how many Hazard cards are drawn into the temporary hand;
- the standard rules determine how many Hazard actions can be played against the company.

The current consolidated rules state that the base Hazard Limit is fixed for the company's movement/hazard phase, based on company size or two, whichever is greater (with the specified sideboard adjustment). It does not increase or decrease opportunistically when a character is eliminated during that phase.

## 5. Route coverage matrix: test the deck against journeys

Before changing Hazard composition, define the route sample. Use only routes that are legal under the chosen movement method and verify each region adjacency against the Region cards.

| Route test | Record before drawing | Why it matters |
|---|---|---|
| Haven to nearby Wilderness site | Declared movement method, exact site path, normal draw | Baseline creature exposure |
| Long Wilderness route | Every region in order, no repeated region | Tests multi-region keys and draw pressure |
| Route through Shadow-land | Exact region sequence and destination type | Tests Shadow-land keys and targeted events |
| Ruins & Lairs destination | Site type and region path separately | Distinguishes site-keyed from region-keyed creatures |
| Return to a Haven | Origin and destination; normal draw basis under the applicable player rules | Prevents assuming every Haven return is low-pressure |

For each route, make a copy of the Hazard list and mark each card as legal, conditional or illegal before selecting plays. This is the only reliable way to see whether the deck has too many dead draws on the Hero's intended itinerary.

## 6. Controlled deck-tuning protocol

Do not change both decks after one difficult game. Use this order:

1. Freeze and photograph or transcribe the exact Hero, Hazard and Location lists.
2. Play three baseline games with the same starting company and objective.
3. Record opening access, route, normal Hazard draw, solo draw, Hazard Limit, legal plays, actual plays, wounds, taps, eliminations and objective outcome.
4. Identify the repeated failure: objective access, company survival, route-inactive Hazards, target-inactive Hazards, or insufficient pressure.
5. Change one variable only. For example, change one Hazard card while keeping the Hero and Location lists fixed.
6. Repeat the same route and scenario before judging the change.
7. Retain a change only when it improves the intended measure without creating a larger problem elsewhere.

A single test can reveal a rules error or an obviously unusable card. It cannot establish a reliable statistical trend.

## 7. Practice lab

### Exercise A — classify a Hazard

A creature requires a named region. The company declares a route that contains the relevant region type but not that named region.

**Answer:** the region type does not substitute for the named-region key. The creature is not playable on that basis. Check the exact printed key against the declared site path and destination.

### Exercise B — legal key, missing target

A support event can modify an eligible creature attack, but no such attack is in play and no creature is being played as part of the same legal chain.

**Answer:** the support event cannot be treated as an independent creature attack. Its target condition must be satisfied under the card text and timing rules.

### Exercise C — eight drawn, five playable

The solo procedure gives the Hazard player eight cards, while the company has a base Hazard Limit of five.

**Answer:** eight is the size of the temporary Hazard hand, not the number of actions allowed. The Hazard player checks legality and may play only within the applicable limit.

### Exercise D — objective not in the opening hand

The Hero does not draw the singleton objective in the opening five.

**Answer:** record the miss and continue only if the scenario has a legal, purposeful plan. Do not invent a mulligan or guarantee that the objective will be drawn. This is one observation, not sufficient evidence to rebuild the deck.

### Exercise E — one card at a time

A test game is lost because the Hazard deck produces several legal attacks in the same movement phase.

**Answer:** do not immediately weaken the Hazard deck. First record the route, exact draw, legal plays, attack outcomes and company decisions. Then compare the result with the baseline games.

## 8. Review checklist before publishing the card lists

The deck pages are not ready to be called definitive until all of the following are complete:

- [ ] Every Hero card is identified by exact printed title and set / manifestation.
- [ ] Every card's quantity is checked against uniqueness and copy limits.
- [ ] The 30 Resource count is reconciled to the actual physical list.
- [ ] The five non-avatar characters and declared Wizard avatar are identified.
- [ ] Every Hazard has exact key, target, timing and creature-count status recorded.
- [ ] The 15 Location cards are confirmed as Hero versions and checked against intended routes.
- [ ] The custom solo construction is visibly distinguished from standard constructed-deck requirements.
- [ ] Three baseline games have been recorded before any balance changes are accepted.

## Sources and rules boundary

- Council of Elrond consolidated rules: https://councilofelrond.org/rules/ — deck construction, Hazard Limit, movement/hazard phase and creature keys. Page reports last update **7 February 2026**.
- My Solo Rules: https://meccg.wordpress.com/my-solo-rules/ — five-card Hero hand, solo Hazard draw, discard/recycle procedure and scenario-specific Hazard deck construction.
- Getting Started: https://meccg.wordpress.com/getting-started/ — recommends beginning with Hero/Wizard decks before moving to Minion play.

**Academy policy:** keep the current physical baseline intact while the exact card lists are reconciled. Do not buy replacements, print proxies, import Minion Arda material or call an untested composition balanced.
